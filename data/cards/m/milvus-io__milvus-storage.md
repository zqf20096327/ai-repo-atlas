# milvus-io/milvus-storage

⭐ 58 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/milvus-io/milvus-storage) · 组织维护

**面向向量数据库的列式存储引擎（基于 Apache Arrow）**

基于 Apache Arrow 构建的列式存储引擎，面向向量数据库与分析型负载。核心机制包括列组存储、以 Parquet 为主的多格式读写（另支持只读访问 Lance/Iceberg/Paimon/Delta Lake 外部表）、基于 manifest 版本化的类 ACID 事务语义、静态密钥/IAM/凭据代理三种云认证方式，以及经共享块缓存路由远程读取的 Talon 组件。提供 Python、Java/Scala FFI/JNI 绑定，C++ 为主实现，需从源码构建。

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

- 列组存储组织以优化 I/O 与压缩
- 多格式外部表只读支持：Lance、Iceberg、Paimon、Delta Lake
- manifest 版本化与冲突解决的类 ACID 事务
- Python/Java/Rust/C++ 多语言 SDK 绑定

## 适用场景

- 为向量数据库提供底层列式存储
- 在原位读取 Parquet/Iceberg 等已有表格式数据
- 对云对象存储上的数据做加密与压缩管理

## 场景标签

 · 领域:数据基础设施/存储

## 证据(README 行号)

> L3: A high-performance columnar storage engine built on Apache Arrow, designed for vector databases and analytical workl
> L22: - **Cloud Native** - Built-in support for major cloud storage providers
> L66: - CMake >= 3.20.0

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `63c62af87c7d` · [字段定义](../../DATASET.md)*
