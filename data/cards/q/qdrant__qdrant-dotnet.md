# qdrant/qdrant-dotnet

⭐ 234 · C# · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/qdrant/qdrant-dotnet) · 组织维护

**.NET 开发者接入 Qdrant 向量数据库的官方 SDK**

Qdrant 向量数据库的 .NET 客户端库，通过 NuGet 分发。高层客户端内部使用 gRPC 通道与 Qdrant 通信，支持 TLS 与 API key 认证配置，并自动在请求 User-Agent 中添加客户端版本标识。README 展示创建集合、插入向量、相似度搜索与条件过滤搜索的用法示例；.NET Framework 下因 gRPC over HTTP/2 支持受限，需额外配置 WinHttpHandler 与 TLS。具体功能用法需参考 Qdrant 主文档。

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

- 提供高层 QdrantClient，内部基于 gRPC 低层客户端
- 支持 TLS 证书校验与 API key 认证配置
- 自动在 User-Agent 添加 qdrant-dotnet 版本标识
- 支持向量插入、相似度搜索与条件过滤搜索

## 适用场景

- 在 .NET 应用中存取与检索向量数据
- 为语义搜索应用构建 Qdrant 客户端接入层
- 在 .NET Framework 项目中通过 TLS 访问 Qdrant

## 场景标签

 · 领域:数据库/向量检索工具

## 证据(README 行号)

> L1: # Qdrant .NET SDK
> L28: Internally, the high level client uses a low level gRPC client to interact with Qdrant.

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/qdrant-dotnet 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 231 --> 235
    line [233, 232, 233, 234, 234]
```

2026-12-03 233 → 2027-01-02 234（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cbc1b6b4282d` · [字段定义](../../DATASET.md)*
