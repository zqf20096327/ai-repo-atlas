# milvus-io/milvus-storage

⭐ 58 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/milvus-io/milvus-storage) · 组织维护 · 中文 README

**面向向量数据库的 Apache Arrow 列式存储引擎**

基于 Apache Arrow 构建的列式存储引擎，提供列组存储、ACID 风格事务（manifest 版本与冲突解决）、静态加密与压缩，主格式为 Parquet 并支持 Vortex 写入及 Lance/Iceberg/Paimon/Delta Lake 只读访问。核心以 C++ 实现，通过 FFI/JNI 提供 Python、Java/Scala、Rust、C++ 多语言 SDK；内置 AWS S3、GCS、Azure Blob、阿里云 OSS 等云存储接入，并可经 Talon 共享块缓存路由远程读。需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多格式支持：Parquet（主）、Vortex 写入，Lance/Iceberg/Paimon/Delta Lake 只读
- 内置多云存储支持（S3/GCS/Azure/OSS/COS/OBS/TOS 及 S3 兼容服务）
- Python/Java/Scala/Rust/C++ 多语言 SDK 绑定
- Talon 共享块缓存路由远程读，支持失败回源重试

## 适用场景

- 为向量数据库提供列式底层存储
- 就地读取已有的 Iceberg/Paimon/Delta Lake 表数据
- 多云环境下统一管理远程对象存储读写

## 场景标签

 · 领域:数据存储/数据库基础设施

## 证据(README 行号)

> L3: A high-performance columnar storage engine built on Apache Arrow, designed for vector databases and analytical workl
> L19: - **Column Group Storage** - Organize columns into groups for optimal I/O and compression

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-storage 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-12-03", "2026-12-16", "2026-12-18"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58, 58]
```

2026-11-19 56 → 2026-12-18 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5cef02ee0ec2` · [字段定义](../../DATASET.md)*
