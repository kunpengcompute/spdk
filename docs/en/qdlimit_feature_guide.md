# QDlimit Feature Guide

<!-- md-trans-meta sourceCommit=d10b5622e64703b8bd8dc0def4236aa6480604b7 translatedAt=2026-12-14T08:58:34.403Z pushedAt=2026-12-15T11:07:09.484Z -->

This document describes the principles, build, configuration, and verification of QDlimit in the SPDK NVMe-oF/RDMA Target to help control backend device concurrency and reduce the impact of request pile-up on a single drive on the shared RDMA buffer.

## Feature Description

### Overview

QDlimit is a backend device concurrency admission control feature provided by the SPDK NVMe-oF/RDMA Target. It limits the number of requests per backend bdev to prevent requests to a slow or busy drive from occupying the shared RDMA data buffer for a long time, thereby helping other backend devices maintain service capability.

QDlimit is intended for NVMe-oF/RDMA scenarios that need to isolate request resources of multiple backend drives. It controls request concurrency rather than a bandwidth upper limit. Setting a smaller depth may reduce the throughput of the target drive, so you should adjust the depth based on device performance and service load.

### Principles

The data buffer of the NVMe-oF/RDMA transport is shared by multiple connections and namespaces. Before a request applies for a data buffer, QDlimit checks the concurrency depth based on the backend bdev corresponding to the request: if the limit is not exceeded, the request continues to apply for a buffer; when the limit is reached, the request enters the wait queue of the bdev and continues to be processed after existing requests release resources.

QDlimit is configured per backend bdev. `depth` indicates the maximum number of in-flight requests allowed on each Target poll core that actually processes I/O for the bdev. Therefore, the global concurrency upper limit of a bdev is approximately `depth × number of poll groups that actually process I/O for the bdev`. This is a concurrency admission limit and does not mean that the upper limit can be reached at all times.

### Application Scenarios

- Multiple backend drives share the RDMA transport buffer, and one of the drives is slow or heavily loaded, which may accumulate many in-flight requests.
- You need to control the request concurrency of a specific bdev and observe its impact on the throughput and latency of other bdevs.
- You can adjust the concurrency depth to make trade-offs among target device throughput, latency, and shared buffer usage.

### Constraints

- QDlimit takes effect only for the NVMe-oF/RDMA transport.
- The configuration is specified by backend bdev name, for example, `Nvme0n1`; it cannot be set by NQN or NSID.
- `depth` is the concurrency upper limit for each poll core that actually processes I/O for the bdev. The global upper limit depends on the number of poll groups that actually participate in the processing.
- Setting `depth` to `0` means no limit.
- The configuration can be dynamically modified at runtime, but it is not saved across `spdk_tgt` restarts; it needs to be reconfigured after the Target restarts.
- QDlimit limits request concurrency and does not directly set or guarantee network bandwidth.

## Installation and Deployment

QDlimit is integrated into the SPDK NVMe-oF/RDMA Target and does not require a separate software package. Build SPDK from the `dev_L0` source branch that includes QDlimit, and configure it through RPC after the Target is running.

### Environment Requirements

**Table 1 Hardware requirements**

| Hardware | Requirement |
| --- | --- |
| NIC | An RDMA-capable NIC. |
| Storage | NVMe devices used as the Target backend. |
| NUMA | It is recommended that the NIC, NVMe device, and memory be located on the same NUMA node. |

**Table 2 OS and software requirements**

| Software | Requirement |
| --- | --- |
| OS | openEuler 22.03 LTS SP4 |
| Build tools | Git, C compilation toolchain, and dependencies required by the SPDK RDMA transport. You can run `scripts/pkgdep.sh --rdma` to install the build dependencies. |

To check the device NUMA node, run the following commands and replace the NIC name and block device name with actual values:

```bash
cat /sys/class/net/enp65s0f0np0/device/numa_node
cat /sys/block/nvme0n1/device/device/numa_node
```

If the output is the same, the devices are on the same NUMA node. NUMA inconsistency may affect performance.

### Obtaining the Source Code

You can directly obtain the `dev_L0` branch with QDlimit integrated, or apply the complete patch provided with this guide on the SPDK `v23.01.1` baseline. The patch contains all code and documentation changes of `dev_L0` relative to `v23.01.1`, not limited to QDlimit.

#### Method 1: Obtaining the dev_L0 Branch

Obtain the source code and initialize the submodules:

```bash
git clone -b dev_L0 --single-branch https://gitcode.com/boostkit/spdk.git spdk-dev_L0
cd spdk-dev_L0
git submodule update --init
git branch --show-current
```

The expected output of the branch query is as follows.

```output
dev_L0
```

#### Method 2: Applying the Patch on the SPDK v23.01.1 Baseline

Run the following commands in sequence in the same Linux terminal.

1. In the root directory of the `master` branch of the documentation repository, export the patch for the current commit and verify the SHA-256 against the original file stored in Git. The patch is saved in a temporary directory.

   ```bash
   patch_name=spdk_v23.01.1_dev_L0.patch
   patch_dir=$(mktemp -d)
   patch_file="$patch_dir/$patch_name"
   git show "HEAD:$patch_name" > "$patch_file"
   expected=$(git show "HEAD:$patch_name" | sha256sum | cut -d ' ' -f 1)
   printf '%s  %s\n' "$expected" "$patch_file" | sha256sum --check
   ```

   If `OK` is displayed after the patch path in the output, the file is complete. If `FAILED` is displayed, obtain the patch matching the current documentation version again.

2. Obtain the SPDK baseline in the directory at the same level as the documentation repository, and confirm that the working tree is clean.

   ```bash
   cd ..
   git clone --branch v23.01.1 --single-branch https://gitcode.com/boostkit/spdk.git spdk-v23.01.1
   cd spdk-v23.01.1
   git submodule update --init
   git status --short
   ```

   At this point, `git status --short` should produce no output.

3. Check whether the patch can be applied to the current source code.

   ```bash
   git apply --check "$patch_file"
   echo $?
   ```

   When `git apply --check` succeeds, it usually produces no output, and the subsequent `echo $?` displays `0`. If the exit code is non-zero, check the baseline version and file status based on the error message and try again.

4. After the check passes, apply the patch and view the changes.

   ```bash
   git apply "$patch_file" && git status --short --untracked-files=all
   ```

   Example output (excerpt):

   ```output
    M lib/nvmf/nvmf_rpc.c
   ?? lib/nvmf/qdlimit.c
   ```

   In the second column, `M` indicates that an existing file has been modified, and `??` indicates that a new file has not yet been tracked by Git. Unchanged files do not appear in the list.

### Compiling SPDK

Install the RDMA build dependencies on a system that supports `scripts/pkgdep.sh`, and then configure and compile:

```bash
sudo -E ./scripts/pkgdep.sh --rdma
./configure --with-rdma
make -j"$(nproc)"
```

After the build is complete, the Target program is located at `build/bin/spdk_tgt`. You can use the following command to confirm that the program has been generated:

```bash
test -x ./build/bin/spdk_tgt && echo "spdk_tgt build success"
```

The output on success is as follows.

```output
spdk_tgt build success
```

When a PCIe NVMe device is used as the backend, first check the device address and current driver to confirm the NVMe device used for testing.

```bash
sudo ./scripts/setup.sh status
```

After confirming that the device does not carry system or service data, prepare 4096 MiB of huge page memory and bind the test device. Replace the example PCI address with the address confirmed in the previous step.

```bash
sudo HUGEMEM=4096 PCI_ALLOWED=0000:5d:00.0 ./scripts/setup.sh
```

## Feature Usage

### Enabling QDlimit

1. Start the Target, and adjust the CPU mask based on the available cores on the machine. The following example uses cores 0–7:

   ```bash
   ./build/bin/spdk_tgt -m 0xff
   ```

2. Create an RDMA transport, attach the NVMe controller to create the backend bdev, and then configure the subsystem, namespace, and listener. Replace the PCIe address, NIC IP, and port with actual values.

   ```bash
   ./scripts/rpc.py nvmf_create_transport -t RDMA -q 128 -m 127 -c 4096 -i 131072 -u 131072 -a 128 -n 480 -b 32

   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme0 -t PCIe -a 0000:5d:00.0

   ./scripts/rpc.py nvmf_create_subsystem nqn.2016-06.io.spdk:cnode1 -a -s SPDK00000000000001 -m 8
   ./scripts/rpc.py nvmf_subsystem_add_ns nqn.2016-06.io.spdk:cnode1 Nvme0n1
   ./scripts/rpc.py nvmf_subsystem_add_listener nqn.2016-06.io.spdk:cnode1 -t RDMA -a <NIC_IP> -s 4420
   ```

3. Confirm the actual bdev name:

   ```bash
   ./scripts/rpc.py bdev_get_bdevs
   ```

4. Set the maximum in-flight depth per poll core for the specified bdev. For example, set the depth of `Nvme0n1` to `16`:

   ```bash
   ./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 16
   ```

   The command returns `true` on success. To limit multiple drives, call this RPC for each backend bdev separately. Bdevs for which no non-zero depth is set are not subject to QDlimit.

### Verifying QDlimit

Query the current depth:

```bash
./scripts/rpc.py nvmf_qdlimit_get_depth Nvme0n1
```

Example output:

```output
{
  "bdev_name": "Nvme0n1",
  "depth": 16
}
```

When the client generates I/O load, query the runtime statistics:

```bash
./scripts/rpc.py nvmf_qdlimit_get_stats Nvme0n1
```

Example output:

```output
{
  "bdev_name": "Nvme0n1",
  "depth": 16,
  "total_inflight": 52,
  "num_poll_groups": 4
}
```

When throttling is enabled, `total_inflight` is the total number of requests on all poll groups for the bdev that currently occupy QDlimit quotas, which may include requests still waiting for a data buffer. `num_poll_groups` is the number of poll groups that currently retain statistics entries for the bdev. When `depth` is greater than `0` and the configuration is stable, `depth × num_poll_groups` can be used as the concurrency upper limit to evaluate the throttling effect.

### Using perf for Load Verification

Use SPDK `perf` on the client to generate an RDMA read load. The following example connects to two Target addresses and four namespaces. Adjust the addresses, ports, NQNs, namespaces, and CPU mask according to the actual topology:

```bash
./build/examples/perf \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip1> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:1" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip1> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:2" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip2> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:3" \
  -r "trtype:RDMA adrfam:IPv4 traddr:<ip2> trsvcid:4420 subnqn:nqn.2016-06.io.spdk:cnode1 ns:4" \
  -o 131072 -q 1 -w read -t 60 -c 0xF
```

`-w read` indicates sequential read, `-o` sets the I/O size (bytes), `-q` sets the queue depth per namespace, `-t` sets the run time (seconds), and `-c` sets the client CPU mask. During verification, you can gradually increase `-q` and query the QDlimit statistics on the Target to observe whether the concurrency is limited by the configuration. When comparing throughput and latency under different `depth` values, keep the client load, device, and network configurations consistent.

You can dynamically adjust the depth during the run:

```bash
./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 8
```

Set the depth to `0` to disable throttling for the bdev:

```bash
./scripts/rpc.py nvmf_qdlimit_set_depth Nvme0n1 0
```

Query the statistics after throttling is disabled:

```bash
./scripts/rpc.py nvmf_qdlimit_get_stats Nvme0n1
```

After throttling is disabled, new requests are no longer counted in the QDlimit in-flight statistics, and `total_inflight` returns the string `"NA"`, indicating that this statistic is not applicable. If 4 poll groups have previously established statistics entries for the bdev, the output example is as follows:

```output
{
  "bdev_name": "Nvme0n1",
  "depth": 0,
  "total_inflight": "NA",
  "num_poll_groups": 4
}
```

## More Functions

- For the implementation and design description of QDlimit, see [QDlimit NVMe-oF/RDMA Design Spec](https://gitcode.com/boostkit/spdk/blob/dev_L0/docs/superpowers/specs/qdlimit-nvmf-rdma-design-EN.md).

## Change History

| Version | Date | Description |
| ---- | ---- | ---- |
| 01 | 2026-12-30 | This is the first official release. |
