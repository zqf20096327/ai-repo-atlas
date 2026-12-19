# milvus-io/milvus-sdk-rust

⭐ 102 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/milvus-io/milvus-sdk-rust) · 组织维护

**Milvus 向量数据库的官方 Rust 客户端 SDK**

面向 Rust 开发者接入 Milvus 向量数据库的官方 SDK，提供 ClientV2 请求/响应式 API（原 Client API 处于维护模式），覆盖连接、集合创建、Schema、索引、插入/加载、搜索、RBAC 等操作。通过 cargo 添加依赖并配合 Tokio 运行时使用，要求 Rust 1.86+。支持 gRPC zstd 压缩（默认关闭）、MILVUS_URI/MILVUS_TOKEN 环境变量配置，可选 tracing 特性做诊断，不记录凭据与向量数据。仓库附 8 个教程项目与 V1/V2 示例。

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

- ClientV2 当前 API 与处于维护模式的 Client V1 API 并存
- 支持 gRPC zstd 压缩连接（默认关闭）
- 可选 tracing 特性诊断，不记录凭据与向量数据
- 仓库提供 8 个独立 Cargo 教程项目与 V2 示例

## 适用场景

- 在 Rust 应用中连接 Milvus 进行向量插入与搜索
- 通过教程项目从入门到进阶学习 Milvus 操作
- 对 SDK 交互进行分级日志诊断

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: The official Rust SDK for Milvus.
> L16: New applications should use `ClientV2`, which provides the current request/response-style API.
> L48: This program expects Milvus at `http://localhost:19530` and uses `root:Milvus` by default. For

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-rust 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-06", "2026-12-16", "2026-12-19"]
    y-axis "stars" 98 --> 103
    line [99, 100, 101, 102, 102]
```

2026-11-20 99 → 2026-12-19 102（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9d3b944ffb02` · [字段定义](../../DATASET.md)*
