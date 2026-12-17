# QDlimit Release Notes

<!-- md-trans-meta sourceCommit=9ca0fee380307f091109be39f1cfe5f10e68276d translatedAt=2026-12-14T08:58:34.403Z pushedAt=2026-12-15T11:07:09.484Z -->

## Version Mapping

### Product Version Information

| Item | Information |
| --- | --- |
| Product Name | Kunpeng BoostKit |
| Product Version | 26.3.0 |
| Software Name | SPDK NVMe-oF/RDMA Target |
| Deliverable | Source code and complete change patch based on SPDK `v23.01.1` |

### Software Versions

| Software Type | Version or Requirement |
| --- | --- |
| SPDK | `v23.01.1` baseline and `dev_L0` branch changes |
| OS | openEuler 22.03 LTS SP4 |
| RDMA software stack | Drivers and user-space libraries compatible with the RDMA NIC and the SPDK RDMA transport |
| Build dependencies | Dependencies required by SPDK `scripts/pkgdep.sh --rdma` |

### Hardware Versions

| Item | Requirement |
| --- | --- |
| Processor | New Kunpeng 920 processor model |
| iBMC | V365 or later |
| BIOS | V1.5 or later |

### Virus Scan Results

N/A

## Version Description

### Change Description

This version adds the QDlimit feature to SPDK `v23.01.1`, with the following main changes:

- Added QDlimit concurrency admission control for NVMe-oF/RDMA, which supports setting and querying the depth per backend bdev, viewing runtime statistics, and adjusting the depth at runtime.
- Added memory allocation adaptation and data flow control changes related to the L0 data pool, and supplemented the enablement instructions.
- Added auxiliary scripts and test tools for RDMA Target latency statistics.
- Added unit tests and integration tests related to QDlimit, the L0 data pool, RDMA transport, and other modules.
- Updated related configurations, RPC, Python bindings, and user documents.

For the complete changes, refer to `spdk_v23.01.1_dev_L0.patch` in the source code root directory. For the application method, see "Applying the Patch on the SPDK v23.01.1 Baseline" in the [QDlimit Feature Guide](qdlimit_feature_guide.md).

### Resolved Issues

- Fixed the reclamation issue of the in-flight request count for QDlimit under large-depth configurations, and added parameter validation for backend bdevs.
- Fixed the issue where the in-flight request statistics are displayed as `0` when QDlimit is disabled. After the depth is set to `0`, `total_inflight` of `nvmf_qdlimit_get_stats` returns the string `"NA"`.
- Supplemented unit tests for concurrency admission, statistics, and related resource reclamation paths.

### Known Issues

No known remaining issues are recorded.

## Related Documentation

| Name | Description | Delivery Form |
| --- | --- | --- |
| [QDlimit Feature Guide](qdlimit_feature_guide.md) | Describes QDlimit principles, build, configuration, verification, and patch application methods. | Open-source repository |
| `spdk_v23.01.1_dev_L0.patch` | Complete changes from the SPDK `v23.01.1` baseline to `dev_L0`. | Repository file/standalone patch |

### Obtaining Documentation

Visit the [BoostKit SPDK open-source repository](https://gitcode.com/boostkit/spdk) to browse and obtain the source code and related documents. The complete patch is located in the repository root directory and can also be distributed as a standalone file.

## Change History

| Version | Date | Description |
| ---- | ---- | ---- |
| 01 | 2026-12-30 | This is the first official release. |
