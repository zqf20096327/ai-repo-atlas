# milvus-io/milvus-storage

⭐ 58 · C++ · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/milvus-io/milvus-storage) · 组织维护

**面向向量数据库的 Apache Arrow 列式存储引擎**

以 C++ 为核心实现、通过 FFI/JNI 提供 Python、Java/Scala、Rust 绑定的列式存储引擎，基于 Apache Arrow 构建，面向向量数据库与分析型负载。提供列组存储、Parquet 与 Vortex 多格式、manifest 版本化的类 ACID 事务、静态加密与压缩，并可读写 Lance/Iceberg/Paimon/Delta Lake 外部表。支持 S3/GCS/Azure/OSS 等多云存储，含访问密钥、跨账号角色假定与短时凭证代理机制，以及 Talon 共享块缓存读路由。需从源码构建（CMake、C++20 编译器、Conan、Rust 工具链）。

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

- 基于 Apache Arrow 的列组存储，支持 Parquet 与 Vortex 格式
- 只读支持 Lance、Iceberg、Paimon、Delta Lake 外部表并可选快照
- manifest 版本化提供类 ACID 事务与冲突解决
- 多语言 SDK：Python FFI（PyArrow 集成）、Java/Scala JNI、Rust、C++

## 适用场景

- 为向量数据库提供本地与云端对象存储的底层格式
- 在多云对象存储上以统一属性配置读写数据
- 以外部表方式就地读取已有的 Iceberg/Paimon/Delta Lake 数据

## 场景标签

 · 领域:数据基础设施/存储

## 证据(README 行号)

> L3: A high-performance columnar storage engine built on Apache Arrow, designed for vector databases and analytical workl
> L23: - **Multi-Language SDKs** - Python, Java/Scala, Rust, and C++ bindings

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-storage 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-16", "2027-01-01"]
    y-axis "stars" 55 --> 59
    line [56, 57, 58, 58]
```

2026-12-02 56 → 2027-01-01 58（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `dd1b6083678c` · [字段定义](../../DATASET.md)*
