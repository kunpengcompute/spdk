# qdlimit 特性指南

本文介绍 SPDK NVMe-oF/RDMA Target 中 qdlimit 的原理、构建、配置和验证，帮助控制后端设备并发，减少单盘请求堆积对共享 RDMA buffer 的影响。

## 特性描述

### 简介

qdlimit 是 SPDK NVMe-oF/RDMA Target 提供的后端设备并发准入控制功能。它按后端 bdev 限制请求数量，避免某块慢盘或繁忙盘的请求长期占用共享 RDMA data buffer，从而帮助其他后端设备维持服务能力。

qdlimit 适用于需要隔离多块后端盘请求资源的 NVMe-oF/RDMA 场景。它控制的是请求并发，不是带宽上限；设置较小的深度可能降低目标盘吞吐，应结合设备性能和业务负载调节。

### 原理描述

NVMe-oF/RDMA transport 的 data buffer 由多个连接和 namespace 共用。请求申请 data buffer 前，qdlimit 根据该请求对应的后端 bdev 检查并发深度：未超过限制时继续申请 buffer；达到限制时，请求进入该 bdev 的等待队列，待已有请求释放资源后再继续处理。

qdlimit 的配置对象是后端 bdev，而不是 NQN 或 namespace ID。同一 bdev 映射出的多个 namespace 共用同一份限制。`depth` 表示每个实际处理该 bdev I/O 的 Target poll core 上允许的最大在途请求数，因此某块 bdev 的全局并发上限约为 `depth × 实际处理该 bdev I/O 的 poll group 数量`。这是并发准入限制，不代表所有时刻都能达到该上限。

### 应用场景

- 多块后端盘共享 RDMA transport buffer，且其中一块盘较慢或负载较高，可能积压较多在途请求。
- 需要控制特定 bdev 的请求并发，并观察其对其他 bdev 吞吐和时延的影响。
- 通过调节并发深度，在目标设备吞吐、时延和共享 buffer 占用之间进行权衡。

### 约束与限制

- qdlimit 仅对 NVMe-oF/RDMA transport 生效。
- 配置按后端 bdev 名称指定，例如 `Nvme0n1`；不能按 NQN 或 NSID 设置。
- `depth` 是每个实际处理该 bdev I/O 的 poll core 的并发上限。全局上限与实际参与处理的 poll group 数量有关。
- `depth` 设置为 `0` 表示不限制。
- 配置可以在运行时动态修改，但不会跨 `spdk_tgt` 重启保存；Target 重启后需要重新配置。
- qdlimit 限制请求并发，不直接设置或保证网络带宽。

## 安装和部署

qdlimit 集成在 SPDK 的 NVMe-oF/RDMA Target 中，无需单独安装软件包。使用包含 qdlimit 的 `dev_L0` 源码分支构建 SPDK，并在 Target 运行后通过 RPC 配置。

### 环境要求

**硬件要求**

| 硬件 | 要求 |
| --- | --- |
| 网卡 | 支持 RDMA 的网卡。 |
| 存储 | 用于 Target 后端的 NVMe 设备。 |
| NUMA | 建议网卡、NVMe 设备和内存位于同一 NUMA 节点。 |

**操作系统和软件要求**

| 软件 | 要求 |
| --- | --- |
| 操作系统 | openEuler 22.03 LTS SP4。 |
| 构建工具 | Git、C 编译工具链，以及 SPDK RDMA transport 所需依赖。可使用 `scripts/pkgdep.sh --rdma` 安装编译依赖。 |

如需检查设备 NUMA 节点，可执行以下命令，并将网卡名和块设备名替换为实际值：

```bash
cat /sys/class/net/enp65s0f0np0/device/numa_node
cat /sys/block/nvme0n1/device/device/numa_node
```

输出相同表示设备位于同一 NUMA 节点。NUMA 不一致可能影响性能。

### 获取源码

可以直接获取集成 qdlimit 的 `dev_L0` 分支，也可以在 SPDK `v23.01.1` 基线上应用本指南配套的完整 patch。patch 包含 `dev_L0` 相对 `v23.01.1` 的全部代码和文档改动，不限于 qdlimit。

#### 方式一：获取 `dev_L0` 分支

获取源码并初始化子模块：

```bash
git clone -b dev_L0 --single-branch https://gitcode.com/boostkit/spdk.git spdk-dev_L0
cd spdk-dev_L0
git submodule update --init
git branch --show-current
```

最后一条命令应输出 `dev_L0`。

#### 方式二：在 SPDK `v23.01.1` 基线上应用 patch

先获取 SPDK `v23.01.1` 源码并进入源码根目录，将本仓库根目录中的 `spdk_v23.01.1_dev_L0.patch` 复制到该源码根目录。先检查 patch 是否适用于当前源码，再应用 patch：

```bash
git clone https://gitcode.com/boostkit/spdk.git spdk-v23.01.1
cd spdk-v23.01.1
git checkout v23.01.1
git submodule update --init
git apply --check ./spdk_v23.01.1_dev_L0.patch
git apply ./spdk_v23.01.1_dev_L0.patch
```

如果 `git apply --check` 报告冲突或文件不匹配，请确认当前源码为未修改的 `v23.01.1` 基线，并确认使用的是完整 patch。应用后可通过 `git status --short` 查看变更文件。

### 编译 SPDK

在支持 `scripts/pkgdep.sh` 的系统上安装 RDMA 编译依赖，然后配置并编译：

```bash
sudo -E ./scripts/pkgdep.sh --rdma
./configure --with-rdma
make -j"$(nproc)"
```

构建完成后，Target 程序位于 `build/bin/spdk_tgt`。可使用以下命令确认程序已生成：

```bash
test -x ./build/bin/spdk_tgt && echo "spdk_tgt build success"
```

如果使用 PCIe NVMe 设备作为后端，还需要按测试环境准备大页，并将计划交由 SPDK 管理的 PCIe 设备绑定到兼容驱动。操作前先检查设备状态；确认设备用途后再执行绑定：

```bash
sudo ./scripts/setup.sh status
sudo HUGEMEM=4096 ./scripts/setup.sh
```

不要对承载系统盘或其他业务的设备执行绑定操作。

## 使用特性

### 使能 qdlimit

启动 Target，并根据机器可用核心调整 CPU mask。以下示例使用核心 0–7：

```bash
./build/bin/spdk_tgt -m 0xff
```

Target 启动后，创建 RDMA transport、后端 NVMe bdev、subsystem、namespace 和 listener。以下示例展示主要配置步骤；PCIe 地址、网卡 IP 和端口需要替换为实际值：

```bash
./scripts/rpc.py nvmf_create_transport -t RDMA -q 128 -m 127 -c 4096 -i 131072 -u 131072 -a 128 -n 480 -b 32

./scripts/rpc.py bdev_nvme_attach_controller -b Nvme0 -t PCIe -a 0000:5d:00.0

./scripts/rpc.py nvmf_create_subsystem nqn.2016-06.io.spdk:cnode1 -a -s SPDK00000000000001 -m 8
./scripts/rpc.py nvmf_subsystem_add_ns nqn.2016-06.io.spdk:cnode1 Nvme0n1
./scripts/rpc.py nvmf_subsystem_add_listener nqn.2016-06.io.spdk:cnode1 -t RDMA -a <网卡IP> -s 4420
```

可用以下命令确认实际 bdev 名称：

```bash
./scripts/rpc.py bdev_get_bdevs
```

为指定 bdev 设置每个 poll core 的最大在途深度。例如，将 `Nvme0n1` 的深度设为 16：

```bash
./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 16
```

命令成功时返回：

```json
true
```

需要限制多块盘时，分别对每个后端 bdev 调用该 RPC。没有设置非零深度的 bdev 不受 qdlimit 限制。

### 验证 qdlimit

查询当前深度：

```bash
./scripts/rpc.py nvmf_qdlimit_get_depth Nvme0n1
```

返回示例：

```json
{
  "bdev_name": "Nvme0n1",
  "depth": 16
}
```

客户端产生 I/O 负载时，查询运行时统计：

```bash
./scripts/rpc.py nvmf_qdlimit_get_stats Nvme0n1
```

返回示例：

```json
{
  "bdev_name": "Nvme0n1",
  "depth": 16,
  "total_inflight": 52,
  "num_poll_groups": 4
}
```

其中 `total_inflight` 是所有 poll group 上该 bdev 当前持有 buffer 的在途请求总数，`num_poll_groups` 是实际处理过该 bdev I/O 的 poll group 数量。正常情况下，统计值应不高于 `depth × num_poll_groups`。统计由 RPC 线程聚合各 poll group 的实时计数，适合观察限流效果，不是严格同步的硬件计数器。

### 使用 perf 进行负载验证

在客户端使用 SPDK `perf` 产生 RDMA 读负载。以下示例连接两个 Target 地址和四个 namespace；请按实际拓扑调整地址、端口、NQN、namespace 和 CPU mask：

```bash
./build/examples/perf \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip1> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:1" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip1> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:2" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip2> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:3" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip2> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:4" \
  -o 131072 -q 1 -w read -t 60 -c 0xF
```

`-w read` 表示顺序读，`-o` 设置 I/O 大小（字节），`-q` 设置每个 namespace 的队列深度，`-t` 设置运行时间（秒），`-c` 设置客户端 CPU mask。验证时可逐步增加 `-q`，并在 Target 端查询 qdlimit 统计，观察并发是否受配置约束。对比不同 `depth` 下的吞吐和时延时，应保持客户端负载、设备和网络配置一致。

运行期间可以动态调整深度：

```bash
./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 8
```

将深度设置为 `0` 可关闭该 bdev 的限流：

```bash
./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 0
```

## 更多功能

- qdlimit 的实现和设计说明见 [qdlimit NVMe-oF/RDMA 设计文档](https://gitcode.com/boostkit/spdk/blob/dev_L0/docs/superpowers/specs/qdlimit-nvmf-rdma-design-CN.md)。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 补充 qdlimit 的原理、约束、使能和验证说明。 |
