# Enabling IOStash and L0 on the SPDK Target

<!-- md-trans-meta sourceCommit=6c60a36b4b5164454044269629c5e88a927d6c5a translatedAt=2026-12-14T08:58:34.403Z pushedAt=2026-12-15T11:07:09.484Z -->

This document describes how to enable IOStash and L0 on an NVMe over Fabrics (NVMe-oF) RDMA Target,
and how to measure foreground service bandwidth using SPDK perf.

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> You are advised to bind `spdk_tgt` to cores on the same physical CPU, allocate huge pages from the local memory of that CPU,
> and use NICs and NVMe drives connected to that CPU to reduce cross-processor access.

## Recommended Enablement Strategy

Enable IOStash first and leave `SPDK_NVMF_L0_ENABLE` unset.
In this case, you can use native SPDK, and the RDMA transport uses the default DPDK memory pool.

If the backend memory bandwidth is still a bottleneck, enable L0 on top of it. In this case, you need to load the L0 driver and rebuild SPDK with the L0 patch applied.
You are advised to verify the link, bandwidth, and stability with 128 KB I/O blocks and a low concurrency first, and then gradually increase the concurrency.

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> Unless a step requires opening another terminal or restarting the system, run the commands in the same section in the same Bash terminal in sequence to preserve the working directory and variables.

## Comparison Before and After Enabling

Under the same network traffic, the ways in which the NICs and SSDs of a KVC storage node read and write data are shown in **Figure 1 DMA data path comparison**.
In the left figure, both the NIC and SSD access the DDR. In the mixed read/write scenario, the DDR bandwidth occupied by them is 4 times the network bandwidth.
In the right figure, after both IOStash and L0 are enabled, the NIC and SSD exchange data through the L3 cache, reducing DDR accesses on cache hits.

Figure 1 DMA data path comparison

![DMA data paths before and after enabling IOStash and L0](figures/iostash_enablement_comparison.png)

## Configuring the BIOS

1. Access the BIOS and choose the following menus in sequence to find `Cache Mode`.

   ```output
   Advanced -> Performance Config -> Cache Mode
   ```

2. Set `Cache Mode` to the following value.

   ```output
   in:share out:share
   ```

3. Save the BIOS configuration and restart the system.

## Compiling SPDK

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> When L0 is used, the Linux system header file `<sys/mman.h>` must provide `MAP_FIXED_NOREPLACE`,
> and the running kernel must also support this flag. You can run the following commands to check the header file before compilation.
>
> ```bash
> printf '#include <sys/mman.h>\n' | cc -D_GNU_SOURCE -dM -E - |
>     grep -w MAP_FIXED_NOREPLACE
> ```
>
> If there is no output, check the compilation toolchain and system development header files. Do not replace this flag with `MAP_FIXED`.

Choose one of the following methods to obtain the source code based on the test purpose.

- To verify the L0 patch in this repository, **apply the patch to the original SPDK v23.01.1 (recommended)**.
  Keep the patch file used this time to facilitate reproduction of the test results.
- To track development progress, directly obtain the BoostKit `dev_L0` branch. You do not need to apply the patch again.
  This branch is continuously updated, so record the commit ID used during testing.

Regardless of the method you choose, follow the [Compiling and Preparing NVMe Devices](#compiling-and-preparing-nvme-devices) section to install the RDMA dependencies first and then compile SPDK.

### Applying the Patch on SPDK v23.01.1

1. Save the [L0 patch](../../spdk_v23.01.1_dev_L0.patch) in the root directory of the `master` branch of this repository
   to the working directory.

2. Obtain the SPDK v23.01.1 source code in the working directory.

   ```bash
   git clone --branch v23.01.1 --single-branch https://github.com/spdk/spdk.git \
       spdk-v23.01.1-l0
   ```

3. Access the SPDK source root directory and initialize the submodules.

   ```bash
   cd spdk-v23.01.1-l0
   git submodule update --init
   ```

4. Specify the patch path. If the patch has been placed in the source root directory, change the following path to `./spdk_v23.01.1_dev_L0.patch`.

   ```bash
   patch_file=../spdk_v23.01.1_dev_L0.patch
   ```

5. Run the following command to check the patch. If the check passes, the command automatically applies the patch and does not need to be run again.

   ```bash
   git apply --check "$patch_file" && git apply "$patch_file"
   ```

   After the patch is applied successfully, you do not need to obtain the development branch. Directly perform the steps in [Compiling and Preparing NVMe Devices](#compiling-and-preparing-nvme-devices).

### Obtaining the BoostKit dev_L0 Branch

1. Obtain the `dev_L0` branch with L0 integrated.

   ```bash
   git clone -b dev_L0 --single-branch https://gitcode.com/boostkit/spdk.git
   ```

2. Access the SPDK source root directory and initialize the submodules.

   ```bash
   cd spdk
   git submodule update --init
   ```

### Compiling and Preparing NVMe Devices

All subsequent SPDK commands are run in the SPDK source root directory on the corresponding host. Perform the device preparation steps only when a PCIe NVMe drive is used as the backend.

1. Install the SPDK compilation dependencies. The `--rdma` option additionally installs the development files of `libibverbs` and `librdmacm`.

   ```bash
   sudo -E ./scripts/pkgdep.sh --rdma
   ```

2. Enable RDMA and compile SPDK.

   ```bash
   ./configure --with-rdma
   make -j"$(nproc)"
   ```

3. Query the PCI address of the test drive on the server. You can use either of the following commands.

   Use the SPDK script to check the PCI address (BDF) and the currently bound driver.

   ```bash
   ./scripts/setup.sh status
   ```

   If you only need to query the PCI address, you can also use `lspci`.

   ```bash
   lspci -D | grep -Ei 'Non-Volatile'
   ```

4. After confirming that the test drives are not mounted and do not carry system or service data, replace the example PCI addresses with actual ones.
   The following command prepares 4096 MiB of huge pages and limits the binding scope to the specified test devices.

   ```bash
   disks="0000:5d:00.0 0000:5e:00.0 0000:5f:00.0 0000:60:00.0"
   sudo HUGEMEM=4096 PCI_ALLOWED="$disks" ./scripts/setup.sh
   ```

## Enabling and Testing IOStash Separately

### Compiling and Loading IOStash

1. Obtain the `cache_tuner` source code in the working directory.

   ```bash
   git clone https://gitcode.com/openeuler/cache_tuner.git
   ```

2. Access the `cache_stash` directory, and compile and load the kernel module.

   ```bash
   cd cache_tuner/cache_stash
   make -j"$(nproc)"
   sudo insmod cache_stash.ko
   ```

3. Enable LLC stash and query the current status.

   ```bash
   echo 1 | sudo tee /sys/kernel/cache_stash/llc_enable
   cat /sys/kernel/cache_stash/llc_enable
   ```

   When the last command displays the following result, LLC stash is enabled.

   ```output
   1
   ```

### Starting spdk_tgt

Perform the following steps on the server using an account with device access permissions.

1. Clear the L0 switch to ensure that only IOStash is enabled in this run.

   ```bash
   unset SPDK_NVMF_L0_ENABLE
   ```

2. Start the Target. The example uses logical cores 0–7. Adjust the core mask based on the locations of the NIC and test drives.

   ```bash
   ./build/bin/spdk_tgt -m 0xff
   ```

### Configuring the NVMe-oF RDMA Target

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> The IP addresses in this document are for example only. On the server and client, replace them with the actual addresses of the two RDMA ports on the server.
> The subsystem example in this document uses `-a` to allow any host to connect, which applies only to an isolated test network.

1. Open another terminal on the server and access the SPDK source root directory. Set the IP addresses and ports of the two RDMA ports based on the actual network,
   and specify the subsystem name.

   ```bash
   ip1=192.0.2.10
   ip2=198.51.100.10
   port1=4420
   port2=4420
   nqn=nqn.2016-06.io.spdk:cnode1
   ```

2. Create an RDMA transport.

   ```bash
   ./scripts/rpc.py nvmf_create_transport -t RDMA -q 128 -m 127 -c 4096 \
       -i 131072 -u 131072 -a 128 -n 480 -b 32
   ```

3. Replace the example PCI addresses with the actual addresses of the test drives and connect four NVMe controllers.

   ```bash
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme0 -t PCIe -a 0000:5d:00.0
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme1 -t PCIe -a 0000:5e:00.0
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme2 -t PCIe -a 0000:5f:00.0
   ./scripts/rpc.py bdev_nvme_attach_controller -b Nvme3 -t PCIe -a 0000:60:00.0
   ```

4. Create a subsystem and add four namespaces.

   ```bash
   ./scripts/rpc.py nvmf_create_subsystem "$nqn" -a -s SPDK00000000000001 -m 8
   for i in 0 1 2 3; do
       ./scripts/rpc.py nvmf_subsystem_add_ns "$nqn" "Nvme${i}n1"
   done
   ```

5. Add listener addresses for the two RDMA ports.

   ```bash
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip1" -s "$port1"
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip2" -s "$port2"
   ```

### Running perf on the Client

1. Confirm that `spdk_tgt` has been started and configured on the server, and then access the SPDK source root directory on the client.

2. Set the listener addresses, ports, and subsystem name to the same values as those on the server, and generate two RDMA connection parameters.

   ```bash
   ip1=192.0.2.10
   ip2=198.51.100.10
   port1=4420
   port2=4420
   nqn=nqn.2016-06.io.spdk:cnode1
   rdma1="trtype:RDMA adrfam:IPv4 traddr:$ip1 trsvcid:$port1 subnqn:$nqn"
   rdma2="trtype:RDMA adrfam:IPv4 traddr:$ip2 trsvcid:$port2 subnqn:$nqn"
   ```

3. Run the perf read test. The example uses a block size of 128 KB and lasts for 60 seconds.
   You can adjust the request concurrency per namespace using `-q`.

   ```bash
   ./build/examples/perf \
       -r "$rdma1 ns:1" -r "$rdma1 ns:2" \
       -r "$rdma2 ns:3" -r "$rdma2 ns:4" \
       -o 131072 -q 1 -w read -t 60 -c 0xF
   ```

### Reference Test Data

The following data was measured by an internal test tool. The test uses four Huawei V6 drives and a dual-port 100GE CX6 NIC,
with `spdk_tgt` bound to 8 cores. The bandwidth in the table is expressed in GB/s.

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> When you retest with SPDK perf, the end-to-end bandwidth at the same concurrency may vary.

| Number of Drives | Read/Write Mode | Block Size | Requests Per Drive | Client Read Bandwidth | Client Write Bandwidth | Backend Read Bandwidth | Backend Write Bandwidth | Total Backend Bandwidth |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | Read | 128 KB | 16 | 13.96 | 0 | 0.13 | 0.1 | 0.23 |
| 4 | Read | 128 KB | 32 | 19.96 | 0 | 0.34 | 2.06 | 2.4 |
| 4 | Read | 128 KB | 64 | 21.53 | 0 | 1 | 14.9 | 15.9 |
| 4 | Write | 128 KB | 8 | 0 | 18.04 | 0.08 | 0.1 | 0.18 |
| 4 | Write | 128 KB | 16 | 0 | 18.04 | 0.1 | 0.12 | 0.22 |
| 4 | Write | 128 KB | 32 | 0 | 18.04 | 0.57 | 4.11 | 4.68 |

Without IOStash, the ratio of the sum of the backend memory read and write bandwidths to the sum of the client read and write bandwidths is approximately 1:1.
In this test, after IOStash is enabled, when the concurrency per drive does not exceed 32, the total backend bandwidth is significantly lower than the client bandwidth.
In the read test, when the concurrency per drive increases from 32 to 64, the backend write bandwidth increases from 2.06 GB/s to 14.9 GB/s.

## Enabling and Testing L0 on Top of IOStash

### Loading the L0 Driver

The following uses openEuler 22.03 LTS SP4 (AArch64) as an example. The example kernel package already contains the `hisi_l0` driver.

1. Download the [kernel installation package][l0-kernel] from the official openEuler update repository and access the directory containing the package on the server.

2. Confirm that the kernel package applies to the current server, and then install it as `root`.

   ```bash
   rpm -ivh kernel-5.10.0-344.0.0.245.oe2203sp4.aarch64.rpm
   ```

3. Restart the server and confirm that the target kernel is running.

   ```bash
   uname -r
   ```

4. Load the L0 driver and check the device nodes actually provided by the system.

   ```bash
   modprobe hisi_l0
   for dev in /dev/hisi_l0 /dev/hisi_soc_cache_mgmt; do
       if [ -e "$dev" ]; then
           ls -l "$dev"
       fi
   done
   ```

   If neither node exists, check the kernel version and the driver loading result first.
   The account used to start `spdk_tgt` must have read and write permissions on the devices.

[l0-kernel]: https://repo.openeuler.org/openEuler-22.03-LTS-SP4/update/aarch64/Packages/kernel-5.10.0-344.0.0.245.oe2203sp4.aarch64.rpm

### Setting Up the L0 Device and Starting the Target

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> SPDK first attempts to open `/dev/hisi_l0`. It reads `SPDK_NVMF_L0_DEVICE` only if the open operation fails.

1. Stop the Target used in the previous test. Perform the subsequent setup and startup operations in the same terminal on the server.

2. If the kernel provides only `/dev/hisi_soc_cache_mgmt`, set the alternate device path.
   If `/dev/hisi_l0` can be opened, skip this step.

   ```bash
   export SPDK_NVMF_L0_DEVICE=/dev/hisi_soc_cache_mgmt
   ```

3. Enable L0. The switch accepts `1`, `y`, `yes`, `true`, and `on`, case-insensitively.
   Any other value or an unset value disables L0.

   ```bash
   export SPDK_NVMF_L0_ENABLE=1
   ```

4. Start `spdk_tgt`.

   ```bash
   ./build/bin/spdk_tgt -m 0xff
   ```

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> After switching terminals, you need to set the environment variables again. Changing environment variables does not change the buffer pool of an already running process.

### Configuring and Verifying the RDMA Transport

1. Open another terminal on the server and access the SPDK source root directory.
   Run the RPC commands in the [Configuring the NVMe-oF RDMA Target](#configuring-the-nvme-of-rdma-target) section.

2. Query the RDMA transport configuration and check whether `io_unit_size` and `num_shared_buffers`
   are consistent with `-u` and `-n`, respectively.

   ```bash
   ./scripts/rpc.py nvmf_get_transports --trtype RDMA
   ```

3. Find the `spdk_tgt` process started in this run and record its PID.

   ```bash
   pgrep -a -x spdk_tgt
   ```

4. Replace `12345` in the example with the actual PID and check the L0 device mapping.

   ```bash
   pid=12345
   grep -E '/dev/(hisi_l0|hisi_soc_cache_mgmt)( |$)' "/proc/$pid/maps"
   ```

   After L0 is enabled, the corresponding device mapping should be visible. If other device paths are used, adjust the matching condition accordingly.

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> If no mapping is found, check the startup environment, device permissions, and server error logs. If
> `Unable to allocate L0-backed buffer pool for transport RDMA` is displayed,
> the L0 buffer pool failed to be allocated. The current patch no longer prints a log message for successful allocation.

### Calculating the Buffer Pool Size and Concurrency Limit

You are advised to keep the effective capacity `u × n` of the shared buffers within 60 MiB.
Here, `u` is the number of bytes of a single buffer specified by `-u`, and `n` is the number of shared buffers specified by `-n`.

Each buffer also requires 4096 bytes of alignment space. Round `n × (u + 4096)` up to an integer multiple of 2 MiB
to obtain the actual allocation size passed to `mmap_alloc`. The value should be between 2 MiB and 64 MiB.
For example, `-u 131072 -n 480` corresponds to an effective capacity of 60 MiB and an actual allocation of 62 MiB.

During client stress tests, you are advised to meet the following conditions at the same time to prevent I/O stalls caused by insufficient buffers.

- The request concurrency per drive `-q` does not exceed half of `n`.
- The total in-flight data volume `concurrency per drive × bytes per I/O × number of drives` does not exceed half of the effective capacity.

For example, in a separate test instance, you can use the following configuration.

```bash
./scripts/rpc.py nvmf_create_transport -t RDMA -q 1024 -m 127 -c 4096 \
    -i 32768 -u 32768 -a 128 -n 64 -b 0
```

In this case, the effective capacity is 2 MiB, and the total in-flight data volume is recommended not to exceed 1 MiB.
With 8 drives and a block size of 32 KB, the maximum concurrency per drive is 4, that is, `8 × 4 × 32768 = 1048576` bytes.

## Comparing Foreground Service Bandwidth Under Background Traffic

Background traffic such as garbage collection and replica replication competes with foreground reads and writes for the L3 cache, increasing DRAM accesses.
In this test, background traffic uses the L3 cache, and the foreground write bandwidth before and after L0 enablement is compared. IOStash is enabled in both runs of tests.

### Test Environment

- The processor is a new Kunpeng 920 processor model, with 2 memory modules installed in P0 and none in P1.
- The NIC is a dual-port 200GE Mellanox ConnectX-7, located on NUMA node 1.
- 8 V7 SSDs are evenly distributed on NUMA nodes 0 and 1.
- The kernel version is `5.10.0-344.0.0.245.oe2203sp4.aarch64`.
- The BIOS uses L3 share mode and the 1P2NUMA configuration, with die interleaving disabled.

### Loading the Driver and Enabling MPAM

1. If the example kernel has not been installed, download the [kernel installation package][l0-kernel] and install it by performing step 2 in the [Loading the L0 Driver](#loading-the-l0-driver) section.
   Run the following command as `root` to enable MPAM.

   ```bash
   grubby --args="mpam=acpi" --update-kernel=ALL
   ```

2. Restart the server and check the kernel version.

   ```bash
   uname -r
   ```

3. Confirm that no process is using the L0 device, reload the driver with the parameters for this scenario, and check the device nodes.

   ```bash
   if [ -d /sys/module/hisi_l0 ]; then
       rmmod hisi_l0
   fi
   modprobe hisi_l0 use_hugetlb=0
   ls -l /dev/hisi_soc_cache_mgmt
   ```

   > ![icon note](public_sys-resources/icon-note.gif) **NOTE**
   >
   > The kernel module name and the device node name can be different. In this example, `rmmod` and `modprobe` use the module name `hisi_l0`,
   > and SPDK accesses L0 through the device node `/dev/hisi_soc_cache_mgmt`.
   > If the device node provided by the system is `/dev/hisi_l0`, check the node and configure SPDK by following the [Setting Up the L0 Device and Starting the Target](#setting-up-the-l0-device-and-starting-the-target) section.

4. Mount the `resctrl` file system.

   ```bash
   mountpoint -q /sys/fs/resctrl || mount -t resctrl resctrl /sys/fs/resctrl
   ```

### Preparing SPDK and IOStash

1. Compile SPDK on the server and client by following the [Compiling SPDK](#compiling-spdk) section.

2. When preparing NVMe devices on the server, add the PCI addresses of the 8 test drives to `PCI_ALLOWED`.

3. Enable IOStash on the server by following the [Compiling and Loading IOStash](#compiling-and-loading-iostash) section.

Both runs of tests use the same core mask, devices, listener addresses, and background load.

### Compiling LMbench on the Server

Prefer reviewed source code and retain the default access permissions of the directory. The following example uses a fixed version of LMbench.

1. As a regular user, obtain the source code in your own working directory and switch to the specified commit.

   ```bash
   git clone https://github.com/redrose2100/lmbench.git
   cd lmbench
   git checkout --detach 0230921c9c0f1cedb41ac2593d642d1f88408134
   ```

2. After checking the source code and build scripts, compile LMbench as a regular user.

   ```bash
   make
   ```

3. Locate `bw_mem` and record the absolute path of its directory.

   ```bash
   find "$PWD/bin" -type f -name bw_mem
   ```

### Starting Background Traffic

Confirm that `numactl` has been installed on the server and that logical cores 16–39 and the memory of NUMA node 0 are available.
The background script will use these resources to run `bw_mem`.

1. Open another regular-user terminal on the server and access the SPDK source root directory. After confirming that the group is not occupied by other services,
   create or reuse the `resctrl` group for this test and view its configuration.

   ```bash
   group=/sys/fs/resctrl/lmbench
   sudo mkdir -p "$group"
   sudo cat "$group/schemata"
   ```

2. Set the background traffic limit to 40% in the bandwidth control format of the test platform. When prompted, enter the complete bandwidth configuration line,
   including the actual resource name, domain ID, and corresponding limit.

   ```bash
   read -r -p "Enter the bandwidth configuration line: " bandwidth
   printf '%s\n' "$bandwidth" | sudo tee "$group/schemata"
   sudo cat "$group/schemata"
   ```

3. After confirming that the readback value is as expected, add the current shell to the group.

   ```bash
   echo "$$" | sudo tee "$group/tasks"
   ```

4. Replace the example path below with the directory recorded in the [Compiling LMbench on the Server](#compiling-lmbench-on-the-server) section, and then start the background task as a regular user.

   ```bash
   bw_dir=/path/to/lmbench/bin/platform
   test -x "$bw_dir/bw_mem" &&
       sh scripts/l0_precise_flow_control/start_background_job.sh "$bw_dir"
   ```

> ![icon note](public_sys-resources/icon-note.gif) **NOTE**
>
> Keep the same group of background tasks running during both runs of tests to avoid duplicate startup.
> Start the foreground service in a separate terminal outside the group to prevent the foreground tasks from inheriting the background bandwidth limit.

### Measuring Foreground Write Bandwidth Without L0

1. Start the Target without L0 on the server.

   ```bash
   export SPDK_NVMF_L0_ENABLE=0
   ./build/bin/spdk_tgt -m 0xff
   ```

2. Open another Bash terminal on the server and access the SPDK source root directory. Replace the 8 PCI addresses in `bdfs` with the actual addresses of the test drives,
   and modify the listener addresses and ports based on the actual network.

   ```bash
   bdfs=(0000:5d:00.0 0000:5e:00.0 0000:5f:00.0 0000:60:00.0
         0000:61:00.0 0000:62:00.0 0000:63:00.0 0000:64:00.0)
   ip1=192.0.2.10
   ip2=198.51.100.10
   port1=4420
   port2=4420
   nqn=nqn.2016-06.io.spdk:cnode1
   ```

3. Create the RDMA transport and subsystem. The effective buffer capacity in the following configuration is `131072 × 320 = 41943040` bytes, or 40 MiB.

   ```bash
   ./scripts/rpc.py nvmf_create_transport -t RDMA -q 1024 -m 127 -c 4096 \
       -i 131072 -u 131072 -a 128 -n 320 -b 0
   ./scripts/rpc.py nvmf_create_subsystem "$nqn" -a -s SPDK00000000000001 -m 8
   ```

4. Connect the 8 test drives, add namespaces, and configure listener addresses.

   ```bash
   for i in "${!bdfs[@]}"; do
       ./scripts/rpc.py bdev_nvme_attach_controller \
           -b "Nvme$i" -t PCIe -a "${bdfs[i]}"
       ./scripts/rpc.py nvmf_subsystem_add_ns "$nqn" "Nvme${i}n1"
   done
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip1" -s "$port1"
   ./scripts/rpc.py nvmf_subsystem_add_listener "$nqn" -t RDMA -a "$ip2" -s "$port2"
   ```

5. Access the SPDK source root directory on the client, set `rdma1` and `rdma2` by following the [Running perf on the Client](#running-perf-on-the-client) section,
   and ensure that the addresses are consistent with those in the server configuration for this run.

6. **A write test overwrites data on the test drives.** Confirm that all 8 namespaces are available for the write test.
   Run a 60-second write test with a block size of 128 KB and a concurrency per drive of 16, and record the total client write bandwidth.

   ```bash
   ./build/examples/perf \
       -r "$rdma1 ns:1" -r "$rdma1 ns:2" \
       -r "$rdma1 ns:3" -r "$rdma1 ns:4" \
       -r "$rdma2 ns:5" -r "$rdma2 ns:6" \
       -r "$rdma2 ns:7" -r "$rdma2 ns:8" \
       -t 60 -w write -o 131072 -q 16 -c 0xff
   ```

### Measuring Foreground Write Bandwidth With L0

1. After the client test is complete, stop the `spdk_tgt` used in the previous run. Keep the background load unchanged.

2. Check the device path by following the [Setting Up the L0 Device and Starting the Target](#setting-up-the-l0-device-and-starting-the-target) section, enable L0, and restart the Target.
   This example uses `/dev/hisi_soc_cache_mgmt`.

   ```bash
   export SPDK_NVMF_L0_DEVICE=/dev/hisi_soc_cache_mgmt
   export SPDK_NVMF_L0_ENABLE=1
   ./build/bin/spdk_tgt -m 0xff
   ```

3. Run the server RPC commands in the [Measuring Foreground Write Bandwidth Without L0](#measuring-foreground-write-bandwidth-without-l0) section again.
   Confirm the device mapping by following the [Configuring and Verifying the RDMA Transport](#configuring-and-verifying-the-rdma-transport) section.

4. Test again using the same client perf command and record the total write bandwidth.

### Comparing the Results

- Use the total write bandwidth when L0 is not enabled as the baseline, and use the same bandwidth unit for both measurements.
- Bandwidth change rate = (Bandwidth after enabling L0 − Baseline bandwidth) ÷ Baseline bandwidth × 100%
- After the test, stop the background task and Target started in this test, and exit the terminal joined to the background group.

## Basic Functions for L0 Memory Allocation

`get_l0_fd` attempts to open the default device `/dev/hisi_l0`.
SPDK handles the alternate device path in `spdk_l0_region_create`.
`mmap_alloc` first reserves virtual address space, aligns the address to 2 MiB, and releases the reserved space,
then uses `MAP_FIXED_NOREPLACE` to map the L0 device. If the address is already occupied, the function retries.

The following example shows how to allocate and free 16 MiB of L0 memory. It should run in a Linux environment that supports L0.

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

After a successful mapping, the CPU can read from and write to the memory through the returned pointer. After use, call `munmap` to unmap the memory,
and then close the device file descriptor. Do not call `free` on the mapped address.

## Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-12-30 | This is the first official release. |
