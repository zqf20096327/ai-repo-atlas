# lancedb/lancedb-go

⭐ 64 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/lancedb/lancedb-go) · 组织维护

**LanceDB 的纯 Go 绑定 SDK，供 Go 开发者接入向量数据库**

LanceDB 的纯 Go 语言的 SDK 绑定：运行时加载已发布的 lancedb-c 共享库，无需 Rust 工具链、C 编译器或 CGO 构建。原生库以 companion module 形式随 Go 模块分发，首次 Connect 校验并解包到本地缓存，运行时不联网下载。提供查询构建器（过滤/列选择/限制）、向量查询、全文检索、索引管理、merge insert、schema 演进、time travel 等接口，数据边界为 Apache Arrow IPC，支持 S3/DynamoDB 云存储配置。要求 Go 1.21+ 与 glibc 2.35+，不支持 Intel macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go 加载 lancedb-c 共享库，无需 Rust 工具链/C 编译器/CGO
- 原生库经 companion module 分发，离线可用，运行时不下载
- 支持向量查询、全文检索、索引管理、merge insert、time travel、schema 演进
- 通过 ConnectWithStorageOptions 配置 S3/DynamoDB 云存储

## 适用场景

- 在 Go 项目中读写 LanceDB 向量数据库
- 构建支持向量检索与全文检索的应用
- 连接 S3 上的 LanceDB 数据并进行查询管理

## 场景标签

 · 领域:数据库/开发工具

## 证据(README 行号)

> L1: # LanceDB Go SDK
> L3: Pure Go bindings for LanceDB. The SDK
> L80: `contracts.ITableVectorQuery` provides `VectorQuery`, and

## 星数曲线

```mermaid
xychart-beta
    title "lancedb/lancedb-go 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-20"]
    y-axis "stars" 61 --> 65
    line [62, 63, 64, 63, 64, 64]
```

2026-11-21 62 → 2026-12-20 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7c933a588438` · [字段定义](../../DATASET.md)*
