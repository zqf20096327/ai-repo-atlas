# milvus-io/milvus-storage

⭐ 58 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/milvus-io/milvus-storage) · 组织维护 · 中文 README

**面向向量数据库的列式存储引擎，供开发者嵌入使用**

基于 Apache Arrow 构建的列式存储引擎，面向向量数据库与分析型负载。核心机制包括按列组组织存储以优化 I/O 与压缩、基于 manifest 版本化的类 ACID 事务语义、多格式外部表读取（Parquet/Vortex 为主，只读支持 Lance/Iceberg/Paimon/Delta Lake）。提供 C++ 核心（CMake/Conan 从源码构建）及 Python FFI、Java JNI 绑定。内置 AWS S3、GCS、Azure、阿里云 OSS 等多家云存储支持，含静态密钥、IAM、跨账号访问与短时凭证代理等认证方式。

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

- 基于 Apache Arrow 的列组存储与类 ACID manifest 版本化事务
- 多格式外部表只读支持：Lance、Iceberg、Paimon、Delta Lake
- 支持 S3/GCS/Azure/OSS/COS/OBS/TOS 等云存储及 S3 兼容服务（MinIO、R2、RustFS）
- C++ 核心 + Python/Java/Scala 绑定，静态密钥与 IAM 等多种云认证方式

## 适用场景

- 为向量数据库提供底层列式存储层
- 在云对象存储上读写带事务语义的列式数据
- 以外部表方式原位读取已有的 Parquet/Lance/Iceberg 等数据

## 场景标签

 · 领域:数据基础设施/存储

## 证据(README 行号)

> L3: A high-performance columnar storage engine built on Apache Arrow, designed for vector databases and analytical workl
> L23: - **Multi-Language SDKs** - Python, Java/Scala, Rust, and C++ bindings

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-storage 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-16", "2026-12-26"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58, 58]
```

2026-11-27 56 → 2026-12-26 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `987f287b76cf` · [字段定义](../../DATASET.md)*
