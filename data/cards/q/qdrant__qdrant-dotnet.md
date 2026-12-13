# qdrant/qdrant-dotnet

⭐ 233 · C# · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/qdrant/qdrant-dotnet) · 组织维护

**Qdrant 向量数据库的 .NET 官方客户端 SDK**

以 NuGet 包 Qdrant.Client 发布的 .NET 客户端库，用于连接 Qdrant 向量数据库：提供高层客户端封装，内部通过低层 gRPC 客户端与 Qdrant 通信，支持 TLS 与 API key 认证配置、创建集合、写入向量点、相似向量检索与条件过滤检索。用法示例分布于 Qdrant 官方文档；针对 .NET Framework 的 gRPC HTTP/2 限制，README 说明需启用 TLS 并引用 System.Net.Http.WinHttpHandler。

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

- 高层客户端内部使用 gRPC 与 Qdrant 通信
- 支持 TLS 与 API key 认证配置
- 支持集合创建、向量写入、相似检索与条件过滤
- 自动在 User-Agent 中添加客户端版本标识

## 适用场景

- 在 .NET 应用中接入 Qdrant 向量数据库
- 构建向量相似度检索与过滤查询
- 在 .NET Framework 环境配置 TLS 安全连接

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L1: # Qdrant .NET SDK
> L28: Internally, the high level client uses a low level gRPC client to interact with Qdrant.
> L92: await client.CreateCollectionAsync("my_collection",

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/qdrant-dotnet 星数(近 3 点)"
    x-axis ["2026-11-14", "2026-12-02", "2026-12-13"]
    y-axis "stars" 231 --> 234
    line [232, 233, 233]
```

2026-11-14 232 → 2026-12-13 233（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `1fa5f1355047` · [字段定义](../../DATASET.md)*
