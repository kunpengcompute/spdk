# qdlimit特性指南

本文介绍SPDK NVMe-oF/RDMA Target中qdlimit的原理、构建、配置和验证，帮助控制后端设备并发，减少单盘请求堆积对共享RDMA buffer的影响。

## 特性描述

### 简介

qdlimit是SPDK NVMe-oF/RDMA Target提供的后端设备并发准入控制功能。它按后端bdev限制请求数量，避免某块慢盘或繁忙盘的请求长期占用共享RDMA data buffer，从而帮助其他后端设备维持服务能力。

qdlimit适用于需要隔离多块后端盘请求资源的NVMe-oF/RDMA场景。它控制的是请求并发，不是带宽上限；设置较小的深度可能降低目标盘吞吐，应结合设备性能和业务负载调节。

### 原理描述

NVMe-oF/RDMA transport的data buffer由多个连接和namespace共用。请求申请data buffer前，qdlimit根据该请求对应的后端bdev检查并发深度：未超过限制时继续申请buffer；达到限制时，请求进入该bdev的等待队列，待已有请求释放资源后再继续处理。

qdlimit按后端bdev配置。`depth`表示每个实际处理该bdev I/O的Target poll core上允许的最大在途请求数，因此某块bdev的全局并发上限约为`depth × 实际处理该bdev I/O的poll group数量`。这是并发准入限制，不代表所有时刻都能达到该上限。

### 应用场景

- 多块后端盘共享RDMA transport buffer，且其中一块盘较慢或负载较高，可能积压较多在途请求。
- 需要控制特定bdev的请求并发，并观察其对其他bdev吞吐和时延的影响。
- 通过调节并发深度，在目标设备吞吐、时延和共享buffer占用之间进行权衡。

### 约束与限制

- qdlimit仅对NVMe-oF/RDMA transport生效。
- 配置按后端bdev名称指定，例如`Nvme0n1`；不能按NQN或NSID设置。
- `depth`是每个实际处理该bdev I/O的poll core的并发上限。全局上限与实际参与处理的poll group数量有关。
- `depth`设置为`0`表示不限制。
- 配置可以在运行时动态修改，但不会跨`spdk_tgt`重启保存；Target重启后需要重新配置。
- qdlimit限制请求并发，不直接设置或保证网络带宽。

## 安装和部署

qdlimit集成在SPDK的NVMe-oF/RDMA Target中，无需单独安装软件包。使用包含qdlimit的`dev_L0`源码分支构建SPDK，并在Target运行后通过RPC配置。

### 环境要求

**表1：硬件要求**

| 硬件 | 要求 |
| --- | --- |
| 网卡 | 支持RDMA的网卡。 |
| 存储 | 用于Target后端的NVMe设备。 |
| NUMA | 建议网卡、NVMe设备和内存位于同一NUMA节点。 |

**表2：操作系统和软件要求**

| 软件 | 要求 |
| --- | --- |
| 操作系统 | openEuler 22.03 LTS SP4。 |
| 构建工具 | Git、C编译工具链，以及SPDK RDMA transport所需依赖。可使用`scripts/pkgdep.sh --rdma`安装编译依赖。 |

如需检查设备NUMA节点，可执行以下命令，并将网卡名和块设备名替换为实际值：

```bash
cat /sys/class/net/enp65s0f0np0/device/numa_node
cat /sys/block/nvme0n1/device/device/numa_node
```

输出相同表示设备位于同一NUMA节点。NUMA不一致可能影响性能。

### 获取源码

可以直接获取集成qdlimit的`dev_L0`分支，也可以在SPDK `v23.01.1`基线上应用本指南配套的完整patch。patch包含`dev_L0`相对`v23.01.1`的全部代码和文档改动，不限于qdlimit。

#### 方式一：获取`dev_L0`分支

获取源码并初始化子模块：

```bash
git clone -b dev_L0 --single-branch https://gitcode.com/boostkit/spdk.git spdk-dev_L0
cd spdk-dev_L0
git submodule update --init
git branch --show-current
```

分支查询的预期回显如下。

```output
dev_L0
```

#### 方式二：在SPDK `v23.01.1`基线上应用patch

以下命令在Linux的同一个终端中依次执行。

1. 在资料仓库的`master`分支根目录，导出当前提交的补丁，并与Git中保存的原文件核对SHA-256。补丁保存在临时目录中。

   ```bash
   patch_name=spdk_v23.01.1_dev_L0.patch
   patch_dir=$(mktemp -d)
   patch_file="$patch_dir/$patch_name"
   git show "HEAD:$patch_name" > "$patch_file"
   expected=$(git show "HEAD:$patch_name" | sha256sum | cut -d ' ' -f 1)
   printf '%s  %s\n' "$expected" "$patch_file" | sha256sum --check
   ```

   回显中补丁路径后显示`OK`表示文件完整。若显示`FAILED`，请重新获取与当前资料版本配套的补丁。

2. 在资料仓库的同级目录获取SPDK基线，确认工作区干净。

   ```bash
   cd ..
   git clone --branch v23.01.1 --single-branch https://gitcode.com/boostkit/spdk.git spdk-v23.01.1
   cd spdk-v23.01.1
   git submodule update --init
   git status --short
   ```

   此时`git status --short`应无输出。

3. 检查补丁能否应用到当前源码。

   ```bash
   git apply --check "$patch_file"
   echo $?
   ```

   `git apply --check`成功时通常无输出，随后`echo $?`显示`0`。若退出码非零，请根据报错核对基线版本和文件状态后重试。

4. 检查通过后应用补丁，并查看变更。

   ```bash
   git apply "$patch_file" && git status --short --untracked-files=all
   ```

   回显示例（节选）：

   ```output
    M lib/nvmf/nvmf_rpc.c
   ?? lib/nvmf/qdlimit.c
   ```

   第二列的`M`表示已有文件被修改，`??`表示新增文件尚未纳入Git跟踪。未变化的文件不会出现在列表中。

### 编译SPDK

在支持`scripts/pkgdep.sh`的系统上安装RDMA编译依赖，然后配置并编译：

```bash
sudo -E ./scripts/pkgdep.sh --rdma
./configure --with-rdma
make -j"$(nproc)"
```

构建完成后，Target程序位于`build/bin/spdk_tgt`。可使用以下命令确认程序已生成：

```bash
test -x ./build/bin/spdk_tgt && echo "spdk_tgt build success"
```

成功时回显如下。

```output
spdk_tgt build success
```

使用PCIe NVMe设备作为后端时，先查看设备地址和当前驱动，确认用于测试的NVMe设备。

```bash
sudo ./scripts/setup.sh status
```

确认设备未承载系统或业务数据后，准备4096 MiB大页内存并绑定测试设备。将示例PCI地址替换为上一步确认的地址。

```bash
sudo HUGEMEM=4096 PCI_ALLOWED=0000:5d:00.0 ./scripts/setup.sh
```

## 使用特性

### 使能qdlimit

1. 启动Target，并根据机器可用核心调整CPU mask。以下示例使用核心0–7：

   ```bash
   ./build/bin/spdk_tgt -m 0xff
   ```

2. 创建RDMA transport，挂载NVMe控制器以创建后端bdev，再配置subsystem、namespace和listener。请将PCIe地址、网卡IP和端口替换为实际值。

   ```bash
   ./scripts/rpc.py nvmf_create_transport -t RDMA -q 128 -m 127 -c 4096 -i 131072 -u 131072 -a 128 -n 480 -b 32

   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme0 -t PCIe -a 0000:5d:00.0

   ./scripts/rpc.py nvmf_create_subsystem nqn.2016-06.io.spdk:cnode1 -a -s SPDK00000000000001 -m 8
   ./scripts/rpc.py nvmf_subsystem_add_ns nqn.2016-06.io.spdk:cnode1 Nvme0n1
   ./scripts/rpc.py nvmf_subsystem_add_listener nqn.2016-06.io.spdk:cnode1 -t RDMA -a <网卡IP> -s 4420
   ```

3. 确认实际bdev名称：

   ```bash
   ./scripts/rpc.py bdev_get_bdevs
   ```

4. 为指定bdev设置每个poll core的最大在途深度。例如，将`Nvme0n1`的深度设为16：

   ```bash
   ./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 16
   ```

   命令成功时返回`true`。需要限制多块盘时，分别对每个后端bdev调用该RPC。没有设置非零深度的bdev不受qdlimit限制。

### 验证qdlimit

查询当前深度：

```bash
./scripts/rpc.py nvmf_qdlimit_get_depth Nvme0n1
```

返回示例：

```output
{
  "bdev_name": "Nvme0n1",
  "depth": 16
}
```

客户端产生I/O负载时，查询运行时统计：

```bash
./scripts/rpc.py nvmf_qdlimit_get_stats Nvme0n1
```

返回示例：

```output
{
  "bdev_name": "Nvme0n1",
  "depth": 16,
  "total_inflight": 52,
  "num_poll_groups": 4
}
```

限流开启时，`total_inflight`是所有poll group上该bdev当前占用qdlimit名额的请求总数，其中可能包含仍在等待数据buffer的请求。`num_poll_groups`是当前保留该bdev统计条目的poll group数量。当`depth`大于`0`且配置稳定时，可用`depth × num_poll_groups`作为并发上限来判断限流效果。

### 使用perf进行负载验证

在客户端使用SPDK `perf`产生RDMA读负载。以下示例连接两个Target地址和四个namespace；请按实际拓扑调整地址、端口、NQN、namespace和CPU mask：

```bash
./build/examples/perf \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip1> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:1" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip1> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:2" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip2> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:3" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip2> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:4" \
  -o 131072 -q 1 -w read -t 60 -c 0xF
```

`-w read`表示顺序读，`-o`设置I/O大小（字节），`-q`设置每个namespace的队列深度，`-t`设置运行时间（秒），`-c`设置客户端CPU mask。验证时可逐步增加`-q`，并在Target端查询qdlimit统计，观察并发是否受配置约束。对比不同`depth`下的吞吐和时延时，应保持客户端负载、设备和网络配置一致。

运行期间可以动态调整深度：

```bash
./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 8
```

将深度设置为`0`可关闭该bdev的限流：

```bash
./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 0
```

查询关闭限流后的统计：

```bash
./scripts/rpc.py nvmf_qdlimit_get_stats Nvme0n1
```

关闭限流后，新请求不再计入qdlimit在途统计，`total_inflight`返回字符串`"NA"`，表示该统计项不适用。如果此前已有4个poll group为该bdev建立了统计条目，返回示例如下：

```output
{
  "bdev_name": "Nvme0n1",
  "depth": 0,
  "total_inflight": "NA",
  "num_poll_groups": 4
}
```

## 更多功能

- qdlimit的实现和设计说明见[qdlimit NVMe-oF/RDMA设计文档](https://gitcode.com/boostkit/spdk/blob/dev_L0/docs/superpowers/specs/qdlimit-nvmf-rdma-design-CN.md)。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。 |
