# 版本说明书

## 版本配套说明

### 产品版本信息

| 项目 | 信息 |
| --- | --- |
| 产品名称 | Kunpeng BoostKit SPDK |
| 产品版本 | 26.03 |
| 软件名称 | SPDK NVMe-oF/RDMA Target |
| 交付内容 | 源码及基于SPDK `v23.01.1`的完整变更patch |

### 软件版本配套说明

| 软件类型 | 版本或要求 |
| --- | --- |
| SPDK | `v23.01.1`基线及`dev_L0`分支改动 |
| 操作系统 | openEuler 22.03 LTS SP4 |
| RDMA软件栈 | 与RDMA网卡及SPDK RDMA transport兼容的驱动和用户态库 |
| 编译依赖 | SPDK `scripts/pkgdep.sh --rdma`所需依赖 |

### 硬件版本配套说明

| 项目 | 要求 |
| --- | --- |
| 处理器 | 鲲鹏920新型号处理器 |
| iBMC版本 | V365及以上 |
| BIOS版本 | V1.5及以上 |

### 病毒扫描结果

本版本以源码和patch形式交付，不包含单独发布的二进制安装包。

## 版本说明

### 更新说明

本版本在SPDK `v23.01.1`增加qdlimit特性，主要内容如下：

- 增加NVMe-oF/RDMA qdlimit并发准入控制，可按后端bdev设置和查询深度、查看运行统计，并支持运行时调整。
- 增加L0数据池相关的内存分配适配和数据流控制改动，并补充使能说明。
- 增加RDMA Target延迟统计辅助脚本和测试工具。
- 增加qdlimit、L0数据池、RDMA transport等相关单元测试和集成测试。
- 更新相关配置、RPC、Python绑定及使用文档。

完整变更以源码根目录的`spdk_v23.01.1_dev_L0.patch`为准。应用方法见《[qdlimit特性指南](qdlimit_feature_guide.md)》中的“在SPDK `v23.01.1`基线上应用patch”。

### 已解决的问题

- 修复qdlimit在大深度配置下的在途请求计数回收问题，并增加后端bdev参数校验。
- 修复qdlimit关闭时在途请求统计显示为`0`的问题。深度设为`0`后，`nvmf_qdlimit_get_stats`的`total_inflight`返回字符串`"NA"`。
- 补充并发准入、统计及相关资源回收路径的单元测试。

### 遗留问题

无已知遗留问题记录。

## 版本配套文档

| 文档名称 | 内容简介 | 交付形式 |
| --- | --- | --- |
| [qdlimit特性指南](qdlimit_feature_guide.md) | 介绍qdlimit原理、构建、配置、验证及patch应用方式。 | 开源仓 |
| `spdk_v23.01.1_dev_L0.patch` | SPDK `v23.01.1`基线到`dev_L0`的完整变更。 | 仓库文件/独立patch |

### 获取文档的方法

可在 [SPDK BoostKit开源仓](https://gitcode.com/boostkit/spdk) 浏览和获取源码及相关文档。完整patch位于仓库根目录，也可作为独立文件分发。

## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2026-12-30 | 第一次正式发布 |
