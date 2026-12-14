# 在 SPDK Target 上使能 io stash 和 L0

本文介绍如何在 NVMe over Fabrics（NVMe-oF）RDMA Target 上启用 io stash 和 L0，
并用 SPDK perf 测量前台业务带宽。

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 建议将 `spdk_tgt` 绑定到同一颗物理 CPU 的核上，在该 CPU 的本地内存中分配大页，
> 并选用连接到该 CPU 的网卡和 NVMe 盘，以减少跨处理器访问。

## 推荐启用策略

先单独启用 io stash，保持 `SPDK_NVMF_L0_ENABLE` 未设置。
此时可以使用原生 SPDK，RDMA transport 使用默认的 DPDK 内存池。

如果后端内存带宽仍是瓶颈，再叠加启用 L0。此时需要加载 L0 驱动，并重新编译带 L0 补丁的 SPDK。
建议先用 128KB 的 I/O 块和较低的并发数验证链路、带宽与稳定性，再逐步提高并发数。

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 除非步骤中要求另开终端或重启系统，同一小节的命令请在同一个 Bash 终端中依次执行，以保留工作目录和变量。

## 使能前后方案对比

在相同网络流量下，KVC 存储节点的网卡和 SSD 读写数据的方式如图 1 DMA 数据路径对比所示。
左图中，网卡和 SSD 都访问 DDR。在图示的混合读写场景中，两者合计占用的 DDR 带宽为网络带宽的 4 倍。
右图中，同时启用 io stash 和 L0 后，网卡和 SSD 通过 L3 缓存交换数据，缓存命中时可减少对 DDR 的访问。

图 1 DMA 数据路径对比

![启用 io stash 和 L0 前后的 DMA 数据路径对比](img/iostash_enablement_comparison.png)

## BIOS 设置

1. 进入 BIOS，依次选择以下菜单，找到 `Cache Mode`。

   ```output
   Advanced -> Performance Config -> Cache Mode
   ```

2. 将 `Cache Mode` 设置为以下值。

   ```output
   in:share out:share
   ```

3. 保存 BIOS 配置并重启系统。

## 编译 SPDK

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 使用 L0 时，Linux 系统头文件 `<sys/mman.h>` 必须提供 `MAP_FIXED_NOREPLACE`，
> 运行内核也需要支持该标志。编译前可执行以下命令检查头文件。
>
> ```bash
> printf '#include <sys/mman.h>\n' | cc -D_GNU_SOURCE -dM -E - |
>     grep -w MAP_FIXED_NOREPLACE
> ```
>
> 如果没有输出，请检查编译工具链和系统开发头文件。请勿将该标志替换为 `MAP_FIXED`。

如果已检出 `dev_L0` 分支，无需重复下载源码或应用补丁。
请在源码根目录执行 `git submodule update --init`，
然后按[编译并准备 NVMe 设备](#编译并准备-nvme-设备)一节操作。

如需重新获取源码，请根据测试目的选择以下一种方式。

- 如需验证 BoostKit 的 L0 补丁，**推荐在原版 SPDK v23.01.1 上应用补丁**。
  保留本次使用的补丁文件，便于复现测试结果。
- 如需跟踪开发进展，请直接获取 BoostKit 的 `dev_L0` 分支，无需再次应用补丁。
  该分支会持续更新，测试时请记录所用的提交 ID。

无论选择哪种方式，都请按[编译并准备 NVMe 设备](#编译并准备-nvme-设备)一节先安装 RDMA 依赖，再编译 SPDK。

### 在 SPDK v23.01.1 上应用补丁

1. 从 [BoostKit SPDK 仓库](https://gitcode.com/boostkit/spdk) 的 `master` 分支根目录
   获取 `spdk_v23.01.1_dev_L0.patch`，保存到工作目录。

2. 在工作目录中获取 SPDK v23.01.1 源码。

   ```bash
   git clone --branch v23.01.1 --single-branch https://github.com/spdk/spdk.git \
       spdk-v23.01.1-l0
   ```

3. 进入 SPDK 源码根目录，初始化子模块。

   ```bash
   cd spdk-v23.01.1-l0
   git submodule update --init
   ```

4. 指定补丁路径。若补丁已放在源码根目录，请将下方路径改为 `./spdk_v23.01.1_dev_L0.patch`。

   ```bash
   patch_file=../spdk_v23.01.1_dev_L0.patch
   ```

5. 执行以下命令检查补丁。检查通过后，命令会自动应用补丁，无需重复执行。

   ```bash
   git apply --check "$patch_file" && git apply "$patch_file"
   ```

   补丁应用成功后，无需再获取开发分支。请直接执行[编译并准备 NVMe 设备](#编译并准备-nvme-设备)中的步骤。

### 获取 BoostKit 的 dev_L0 分支

1. 获取已集成 L0 功能的 `dev_L0` 分支。

   ```bash
   git clone -b dev_L0 --single-branch https://gitcode.com/boostkit/spdk.git
   ```

2. 进入 SPDK 源码根目录，初始化子模块。

   ```bash
   cd spdk
   git submodule update --init
   ```

### 编译并准备 NVMe 设备

后续 SPDK 命令均在相应主机的 SPDK 源码根目录执行。仅在使用 PCIe NVMe 盘作为后端时执行设备准备步骤。

1. 安装 SPDK 编译依赖。`--rdma` 选项会额外安装 `libibverbs` 和 `librdmacm` 的开发文件。

   ```bash
   sudo -E ./scripts/pkgdep.sh --rdma
   ```

2. 启用 RDMA 并编译 SPDK。

   ```bash
   ./configure --with-rdma
   make -j"$(nproc)"
   ```

3. 在服务端查询测试盘的 PCI 地址。以下两条命令任选其一。

   使用 SPDK 脚本查看 PCI 地址（BDF）和当前绑定的驱动。

   ```bash
   ./scripts/setup.sh status
   ```

   如果只需查询 PCI 地址，也可以使用 `lspci`。

   ```bash
   lspci -D | grep -Ei 'Non-Volatile'
   ```

4. 确认测试盘未挂载且不承载系统或业务数据后，将示例 PCI 地址替换为实际地址。
   以下命令准备 4096MiB 大页，并将绑定范围限制在指定的测试设备内。

   ```bash
   disks="0000:5d:00.0 0000:5e:00.0 0000:5f:00.0 0000:60:00.0"
   sudo HUGEMEM=4096 PCI_ALLOWED="$disks" ./scripts/setup.sh
   ```

## 单独使能并测试 io stash

### 编译并加载 io stash

1. 在工作目录中获取 `cache_tuner` 源码。

   ```bash
   git clone https://gitcode.com/openeuler/cache_tuner.git
   ```

2. 进入 `cache_stash` 目录，编译并加载内核模块。

   ```bash
   cd cache_tuner/cache_stash
   make -j"$(nproc)"
   sudo insmod cache_stash.ko
   ```

3. 启用 LLC stash 并查询当前状态。

   ```bash
   echo 1 | sudo tee /sys/kernel/cache_stash/llc_enable
   cat /sys/kernel/cache_stash/llc_enable
   ```

   最后一条命令显示以下结果时，表示已启用 LLC stash。

   ```output
   1
   ```

### 启动 spdk_tgt

在服务端使用具备设备访问权限的账号执行以下步骤。

1. 清除 L0 开关，确保本轮只启用 io stash。

   ```bash
   unset SPDK_NVMF_L0_ENABLE
   ```

2. 启动 Target。示例使用逻辑核 0～7，请根据网卡和测试盘的位置调整核掩码。

   ```bash
   ./build/bin/spdk_tgt -m 0xff
   ```

### 配置 NVMe-oF RDMA Target

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 文中的 IP 地址仅用于示例。请在服务端和客户端将其替换为服务端两个 RDMA 网口的实际地址。
> 本文的子系统示例使用 `-a` 允许任意主机连接，仅适用于隔离的测试网络。

1. 在服务端另开终端，进入 SPDK 源码根目录。按实际组网设置两个 RDMA 网口的 IP 地址和端口，
   并指定子系统名称。

   ```bash
   ip1=192.0.2.10
   ip2=198.51.100.10
   port1=4420
   port2=4420
   nqn=nqn.2016-06.io.spdk:cnode1
   ```

2. 创建 RDMA transport。

   ```bash
   ./scripts/rpc.py nvmf_create_transport -t RDMA -q 128 -m 127 -c 4096 \
       -i 131072 -u 131072 -a 128 -n 480 -b 32
   ```

3. 将示例 PCI 地址替换为测试盘的实际地址，连接四个 NVMe 控制器。

   ```bash
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme0 -t PCIe -a 0000:5d:00.0
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme1 -t PCIe -a 0000:5e:00.0
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme2 -t PCIe -a 0000:5f:00.0
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme3 -t PCIe -a 0000:60:00.0
   ```

4. 创建子系统并添加四个命名空间。

   ```bash
   ./scripts/rpc.py nvmf_create_subsystem "$nqn" -a -s SPDK00000000000001 -m 8
   for i in 0 1 2 3; do
       ./scripts/rpc.py nvmf_subsystem_add_ns "$nqn" "Nvme${i}n1"
   done
   ```

5. 为两个 RDMA 网口添加监听地址。

   ```bash
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip1" -s "$port1"
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip2" -s "$port2"
   ```

### 在客户端运行 perf

1. 确认服务端的 `spdk_tgt` 已启动且配置完成，然后在客户端进入 SPDK 源码根目录。

2. 设置与服务端一致的监听地址、端口和子系统名称，并生成两个 RDMA 连接参数。

   ```bash
   ip1=192.0.2.10
   ip2=198.51.100.10
   port1=4420
   port2=4420
   nqn=nqn.2016-06.io.spdk:cnode1
   rdma1="trtype:RDMA adrfam:IPv4 traddr:$ip1 trsvcid:$port1 subnqn:$nqn"
   rdma2="trtype:RDMA adrfam:IPv4 traddr:$ip2 trsvcid:$port2 subnqn:$nqn"
   ```

3. 运行 perf 读测试。示例使用 128KB 的块大小，持续 60 秒。
   可通过 `-q` 调整每个命名空间的请求并发数。

   ```bash
   ./build/examples/perf \
       -r "$rdma1 ns:1" -r "$rdma1 ns:2" \
       -r "$rdma2 ns:3" -r "$rdma2 ns:4" \
       -o 131072 -q 1 -w read -t 60 -c 0xF
   ```

### 测试数据参考

以下数据由内部测试工具测得。测试使用 4 块华为 V6 盘和一张双端口 100GbE CX6 网卡，
`spdk_tgt` 绑定 8 个核。表中带宽的单位为 GB/s。

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 使用 SPDK perf 复测时，相同并发下的端到端带宽可能有所差异。

| 盘数 | 读写模式 | 块大小 | 每盘请求并发 | 客户端读带宽 | 客户端写带宽 | 后端读带宽 | 后端写带宽 | 后端总带宽 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | 读 | 128KB | 16 | 13.96 | 0 | 0.13 | 0.1 | 0.23 |
| 4 | 读 | 128KB | 32 | 19.96 | 0 | 0.34 | 2.06 | 2.4 |
| 4 | 读 | 128KB | 64 | 21.53 | 0 | 1 | 14.9 | 15.9 |
| 4 | 写 | 128KB | 8 | 0 | 18.04 | 0.08 | 0.1 | 0.18 |
| 4 | 写 | 128KB | 16 | 0 | 18.04 | 0.1 | 0.12 | 0.22 |
| 4 | 写 | 128KB | 32 | 0 | 18.04 | 0.57 | 4.11 | 4.68 |

未启用 io stash 时，后端内存读写带宽之和与客户端读写带宽之和的比值约为 1∶1。
在本次测试中，启用 io stash 后，每盘并发数不超过 32 时，后端总带宽明显低于客户端带宽。
在读测试中，每盘并发数从 32 增至 64 时，后端写带宽从 2.06GB/s 增至 14.9GB/s。

## 叠加使能并测试 L0

### 加载 L0 驱动

以下以 openEuler 22.03 LTS SP4（AArch64）为例。示例内核包已包含 `hisi_l0` 驱动。

1. 从 openEuler 官方更新仓库下载[内核安装包][l0-kernel]，并在服务端进入安装包所在目录。

2. 确认内核包适用于当前服务器后，以 root 身份安装。

   ```bash
   rpm -ivh kernel-5.10.0-344.0.0.245.oe2203sp4.aarch64.rpm
   ```

3. 重启服务器，确认已进入目标内核。

   ```bash
   uname -r
   ```

4. 加载 L0 驱动，检查系统实际提供的设备节点。

   ```bash
   modprobe hisi_l0
   for dev in /dev/hisi_l0 /dev/hisi_soc_cache_mgmt; do
       if [ -e "$dev" ]; then
           ls -l "$dev"
       fi
   done
   ```

   如果两个节点均不存在，请先检查内核版本和驱动加载结果。
   启动 `spdk_tgt` 的账号需要具有设备读写权限。

[l0-kernel]: https://repo.openeuler.org/openEuler-22.03-LTS-SP4/update/aarch64/Packages/kernel-5.10.0-344.0.0.245.oe2203sp4.aarch64.rpm

### 设置 L0 设备并启动 Target

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> SPDK 先尝试打开 `/dev/hisi_l0`。仅当打开失败时，才会读取 `SPDK_NVMF_L0_DEVICE`。

1. 停止上一轮测试的 Target。在服务端同一终端中完成后续设置和启动操作。

2. 如果内核只提供 `/dev/hisi_soc_cache_mgmt`，请设置备用设备路径。
   如果可以打开 `/dev/hisi_l0`，请跳过此步。

   ```bash
   export SPDK_NVMF_L0_DEVICE=/dev/hisi_soc_cache_mgmt
   ```

3. 启用 L0。开关接受 `1`、`y`、`yes`、`true` 和 `on`，不区分大小写。
   其他值或未设置时关闭 L0。

   ```bash
   export SPDK_NVMF_L0_ENABLE=1
   ```

4. 启动 `spdk_tgt`。

   ```bash
   ./build/bin/spdk_tgt -m 0xff
   ```

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 切换终端后需重新设置环境变量。修改环境变量不会改变已运行进程的缓冲池。

### 配置并验证 RDMA transport

1. 在服务端另开终端，进入 SPDK 源码根目录。
   执行[配置 NVMe-oF RDMA Target](#配置-nvme-of-rdma-target)一节的 RPC 命令。

2. 查询 RDMA transport 配置，核对 `io_unit_size` 和 `num_shared_buffers`
   是否分别与 `-u` 和 `-n` 一致。

   ```bash
   ./scripts/rpc.py nvmf_get_transports --trtype RDMA
   ```

3. 查找本次启动的 `spdk_tgt` 进程，记录其 PID。

   ```bash
   pgrep -a -x spdk_tgt
   ```

4. 将示例中的 `12345` 替换为实际 PID，检查 L0 设备映射。

   ```bash
   pid=12345
   grep -E '/dev/(hisi_l0|hisi_soc_cache_mgmt)( |$)' "/proc/$pid/maps"
   ```

   启用 L0 后，应能看到对应的设备映射。使用其他设备路径时，请相应调整匹配条件。

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 若未找到映射，请检查启动环境、设备权限和服务端错误日志。若出现
> `Unable to allocate L0-backed buffer pool for transport RDMA`，
> 说明 L0 缓冲池分配失败。当前版本不再打印分配成功日志。

### 计算缓冲池大小与并发上限

建议将共享缓冲区的有效容量 `u × n` 控制在 60MiB 以内。
其中 `u` 是 `-u` 指定的单个缓冲区字节数，`n` 是 `-n` 指定的共享缓冲区数量。

每个缓冲区还需要 4096 字节的对齐空间。将 `n × (u + 4096)` 向上取整到 2MiB 的整数倍，
得到传给 `mmap_alloc` 的实际申请大小。该值应在 2MiB 到 64MiB 之间。
例如，`-u 131072 -n 480` 对应的有效容量为 60MiB，实际申请 62MiB。

客户端压测时，建议同时满足以下条件，避免缓冲区不足导致 I/O 停滞。

- 每盘并发数 `-q` 不超过 `n` 的一半。
- 总在途数据量 `每盘并发数 × 单次 I/O 字节数 × 盘数` 不超过有效容量的一半。

例如，在单独的测试实例中，可使用以下配置。

```bash
./scripts/rpc.py nvmf_create_transport -t RDMA -q 1024 -m 127 -c 4096 \
    -i 32768 -u 32768 -a 128 -n 64 -b 0
```

此时有效容量为 2MiB，建议总在途数据量不超过 1MiB。
使用 8 块盘和 32KB 的块大小时，每盘并发数最多为 4，即 `8 × 4 × 32768 = 1048576` 字节。

## 对比后台流量下的前台业务带宽

后台垃圾回收和副本复制等流量会与前台读写争用 L3 缓存，增加 DRAM 访问量。
本测试让后台流量使用 L3 缓存，对比前台流量启用 L0 前后的写带宽。两轮测试均启用 io stash。

### 测试环境

- 处理器为鲲鹏 920 新型号，P0 安装 2 根内存条，P1 不安装内存条。
- 网卡为双端口 200GbE Mellanox ConnectX-7，位于 NUMA 节点 1。
- 8 块 V7 SSD 均匀分布在 NUMA 节点 0 和 1。
- 内核版本为 `5.10.0-344.0.0.245.oe2203sp4.aarch64`。
- BIOS 使用 L3 share 模式和 1P2NUMA 配置，关闭 Die 交织。

### 加载驱动并启用 MPAM

1. 如果尚未安装示例内核，请下载[内核安装包][l0-kernel]，按[加载 L0 驱动](#加载-l0-驱动)一节的步骤 2 安装。
   以 root 身份执行以下命令，启用 MPAM。

   ```bash
   grubby --args="mpam=acpi" --update-kernel=ALL
   ```

2. 重启服务器，确认内核版本。

   ```bash
   uname -r
   ```

3. 确认没有进程正在使用 L0 设备，按本场景的参数重新加载驱动并检查设备节点。

   ```bash
   if [ -d /sys/module/hisi_l0 ]; then
       rmmod hisi_l0
   fi
   modprobe hisi_l0 use_hugetlb=0
   ls -l /dev/hisi_soc_cache_mgmt
   ```

   > ![说明](public_sys-resources/icon-note.gif) **说明：**
   >
   > 内核模块名和设备节点名可以不同。本例中，`rmmod` 和 `modprobe` 使用模块名 `hisi_l0`，
   > SPDK 通过设备节点 `/dev/hisi_soc_cache_mgmt` 访问 L0。
   > 如果系统提供的设备节点为 `/dev/hisi_l0`，请检查该节点，并按[设置 L0 设备并启动 Target](#设置-l0-设备并启动-target)一节配置 SPDK。

4. 挂载 resctrl 文件系统。

   ```bash
   mountpoint -q /sys/fs/resctrl || mount -t resctrl resctrl /sys/fs/resctrl
   ```

### 准备 SPDK 和 io stash

1. 按[编译 SPDK](#编译-spdk)一节在服务端和客户端编译 SPDK。

2. 在服务端准备 NVMe 设备时，将 8 块测试盘的 PCI 地址加入 `PCI_ALLOWED`。

3. 按[编译并加载 io stash](#编译并加载-io-stash)一节在服务端启用 io stash。

两轮测试使用相同的核掩码、设备、监听地址和后台负载。

### 在服务端编译 lmbench

优先使用已审核的源码，保留目录的默认访问权限。以下示例使用固定版本的 lmbench。

1. 以普通用户身份在自己的工作目录中获取源码，并切换到指定提交。

   ```bash
   git clone https://github.com/redrose2100/lmbench.git
   cd lmbench
   git checkout --detach 0230921c9c0f1cedb41ac2593d642d1f88408134
   ```

2. 核对源码及构建脚本后，以普通用户身份编译 lmbench。

   ```bash
   make
   ```

3. 查找 `bw_mem` 并记录其所在目录的绝对路径。

   ```bash
   find "$PWD/bin" -type f -name bw_mem
   ```

### 启动后台流量

请确认服务端已安装 `numactl`，且逻辑核 16～39 和 NUMA 节点 0 的内存可用。
后台脚本将使用这些资源运行 `bw_mem`。

1. 在服务端另开普通用户终端，进入 SPDK 源码根目录。确认分组未被其他业务占用后，
   创建或复用本次测试的 resctrl 分组并查看配置。

   ```bash
   group=/sys/fs/resctrl/lmbench
   sudo mkdir -p "$group"
   sudo cat "$group/schemata"
   ```

2. 按测试平台的带宽控制格式，将后台流量上限设为 40%。提示输入时，填写完整的带宽配置行，
   包括实际使用的资源名、域编号和对应的限值。

   ```bash
   read -r -p "请输入带宽配置行：" bandwidth
   printf '%s\n' "$bandwidth" | sudo tee "$group/schemata"
   sudo cat "$group/schemata"
   ```

3. 确认读回值符合预期后，将当前 Shell 加入该组。

   ```bash
   echo "$$" | sudo tee "$group/tasks"
   ```

4. 将下方示例路径替换为[在服务端编译 lmbench](#在服务端编译-lmbench)一节记录的目录，再以普通用户启动后台任务。

   ```bash
   bw_dir=/path/to/lmbench/bin/platform
   test -x "$bw_dir/bw_mem" &&
       sh scripts/l0_precise_flow_control/start_background_job.sh "$bw_dir"
   ```

> ![说明](public_sys-resources/icon-note.gif) **说明：**
>
> 两轮测试期间保持同一组后台任务运行，避免重复启动。
> 在分组外的独立终端启动前台业务，以免前台任务继承后台带宽限制。

### 测量未启用 L0 时的前台写带宽

1. 在服务端启动未启用 L0 的 Target。

   ```bash
   export SPDK_NVMF_L0_ENABLE=0
   ./build/bin/spdk_tgt -m 0xff
   ```

2. 在服务端另开 Bash 终端，进入 SPDK 源码根目录。将 `bdfs` 中的 8 个 PCI 地址替换为测试盘的实际地址，
   并按实际组网修改监听地址和端口。

   ```bash
   bdfs=(0000:5d:00.0 0000:5e:00.0 0000:5f:00.0 0000:60:00.0
         0000:61:00.0 0000:62:00.0 0000:63:00.0 0000:64:00.0)
   ip1=192.0.2.10
   ip2=198.51.100.10
   port1=4420
   port2=4420
   nqn=nqn.2016-06.io.spdk:cnode1
   ```

3. 创建 RDMA transport 和子系统。以下配置的有效缓冲容量为 `131072 × 320 = 41943040` 字节，即 40MiB。

   ```bash
   ./scripts/rpc.py nvmf_create_transport -t RDMA -q 1024 -m 127 -c 4096 \
       -i 131072 -u 131072 -a 128 -n 320 -b 0
   ./scripts/rpc.py nvmf_create_subsystem "$nqn" -a -s SPDK00000000000001 -m 8
   ```

4. 连接 8 块测试盘，添加命名空间并配置监听地址。

   ```bash
   for i in "${!bdfs[@]}"; do
       ./scripts/rpc.py bdev_nvme_attach_controller \
           -b "Nvme$i" -t PCIe -a "${bdfs[i]}"
       ./scripts/rpc.py nvmf_subsystem_add_ns "$nqn" "Nvme${i}n1"
   done
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip1" -s "$port1"
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip2" -s "$port2"
   ```

5. 在客户端进入 SPDK 源码根目录，按[在客户端运行 perf](#在客户端运行-perf)一节设置 `rdma1` 和 `rdma2`，
   确保地址与本轮服务端配置一致。

6. **写测试会覆盖测试盘上的数据。** 请确认 8 个命名空间均可用于写测试。
   执行 60 秒的写测试，块大小为 128KB，每盘并发数为 16，记录客户端总写带宽。

   ```bash
   ./build/examples/perf \
       -r "$rdma1 ns:1" -r "$rdma1 ns:2" \
       -r "$rdma1 ns:3" -r "$rdma1 ns:4" \
       -r "$rdma2 ns:5" -r "$rdma2 ns:6" \
       -r "$rdma2 ns:7" -r "$rdma2 ns:8" \
       -t 60 -w write -o 131072 -q 16 -c 0xff
   ```

### 测量启用 L0 时的前台写带宽

1. 客户端测试结束后，停止上一轮的 `spdk_tgt`。保持后台负载不变。

2. 按[设置 L0 设备并启动 Target](#设置-l0-设备并启动-target)一节检查设备路径，启用 L0 并重新启动 Target。
   本例使用 `/dev/hisi_soc_cache_mgmt`。

   ```bash
   export SPDK_NVMF_L0_DEVICE=/dev/hisi_soc_cache_mgmt
   export SPDK_NVMF_L0_ENABLE=1
   ./build/bin/spdk_tgt -m 0xff
   ```

3. 重新执行[测量未启用 L0 时的前台写带宽](#测量未启用-l0-时的前台写带宽)一节的服务端 RPC 命令。
   按[配置并验证 RDMA transport](#配置并验证-rdma-transport)一节确认设备映射。

4. 使用相同的客户端 perf 命令再次测试，记录总写带宽。

### 对比结果

- 以未启用 L0 时的总写带宽为基准，两次测量使用相同的带宽单位。
- 带宽变化率 =（启用 L0 后的带宽 − 基准带宽）÷ 基准带宽 × 100%。
- 测试结束后，停止本次测试启动的后台任务和 Target，退出加入后台分组的终端。

## L0 内存申请基本函数说明

`get_l0_fd` 尝试打开默认设备 `/dev/hisi_l0`。
SPDK 在 `spdk_l0_region_create` 中处理备用设备路径。
`mmap_alloc` 先预留虚拟地址空间，将地址按 2MiB 对齐并释放预留区，
再使用 `MAP_FIXED_NOREPLACE` 映射 L0 设备。如果地址已被占用，函数会重试。

以下示例展示如何申请并释放 16MiB 的 L0 内存。示例需要在支持 L0 的 Linux 环境中运行。

```c
#include <sys/mman.h>
#include <stdint.h>
#include <stdio.h>
#include <limits.h>
#include <fcntl.h>
#include <unistd.h>
#include <errno.h>
#include <stdlib.h>
#include <string.h>

#ifndef MAP_FIXED_NOREPLACE
#error "L0 requires Linux system headers that define MAP_FIXED_NOREPLACE in <sys/mman.h>"
#endif

#define L0_DEV "/dev/hisi_l0"
#define L0_ALIGN (2UL * 1024UL * 1024UL)
#define L0_RETRY_MAX 5

static inline uintptr_t
align_up_uintptr(uintptr_t value, uintptr_t align)
{
    return (value + align - 1) & ~(align - 1);
}

int
get_l0_fd(void)
{
    return open(L0_DEV, O_RDWR);
}

void *
mmap_alloc(unsigned long size, int fd)
{
    void *reserve_addr;
    void *mapped_addr;
    uintptr_t aligned_addr;
    unsigned long reserve_len;
    int retry = L0_RETRY_MAX;

    if (size == 0 || fd < 0) {
        errno = EINVAL;
        return NULL;
    }

    if (size > ULONG_MAX - L0_ALIGN) {
        errno = EOVERFLOW;
        return NULL;
    }

    reserve_len = size + L0_ALIGN;
    while (retry-- > 0) {
        reserve_addr = mmap(NULL, reserve_len, PROT_NONE,
                            MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
        if (reserve_addr == MAP_FAILED) {
            fprintf(stderr, "reserve mmap failed, errno=%d\n", errno);
            return NULL;
        }

        aligned_addr = align_up_uintptr((uintptr_t)reserve_addr, L0_ALIGN);
        if (munmap(reserve_addr, reserve_len) == -1) {
            return NULL;
        }

        mapped_addr = mmap((void *)aligned_addr, size, PROT_READ | PROT_WRITE,
                           MAP_SHARED | MAP_FIXED_NOREPLACE, fd, 0);
        if (mapped_addr == MAP_FAILED) {
            if (errno == EEXIST || errno == EINVAL) {
                continue;
            }
            fprintf(stderr, "L0 mmap failed, errno=%d\n", errno);
            return NULL;
        }

        if ((uintptr_t)mapped_addr != aligned_addr) {
            munmap(mapped_addr, size);
            errno = EFAULT;
            return NULL;
        }

        memset(mapped_addr, 0, size);
        return mapped_addr;
    }

    errno = EBUSY;
    return NULL;
}

int main(void)
{
    const size_t len = 16UL * 1024 * 1024;
    int fd = get_l0_fd();
    if (fd < 0) {
        const char *path = getenv("SPDK_NVMF_L0_DEVICE");
        if (path != NULL && path[0] != '\0') {
            fd = open(path, O_RDWR | O_CLOEXEC);
        }
    }
    if (fd < 0) {
        perror("open L0 device");
        return 1;
    }

    void *addr = mmap_alloc(len, fd);
    if (addr == NULL) {
        perror("mmap_alloc");
        close(fd);
        return 1;
    }

    int rc = munmap(addr, len);
    if (rc != 0) {
        perror("munmap");
    }
    if (close(fd) != 0) {
        perror("close");
        return 1;
    }
    return rc != 0;
}
```

映射成功后，CPU 可以通过返回的指针读写内存。使用完毕后调用 `munmap` 解除映射，
再关闭设备文件描述符。请勿对映射地址调用 `free`。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布。 |
