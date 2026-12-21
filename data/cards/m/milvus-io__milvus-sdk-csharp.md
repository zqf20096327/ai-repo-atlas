# milvus-io/milvus-sdk-csharp

⭐ 141 · C# · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/milvus-io/milvus-sdk-csharp) · 组织维护

**Milvus 向量数据库的官方 C#/.NET 客户端 SDK**

提供两个版本的客户端程序集：V2（Milvus.Client.V2，当前版本，请求/响应式 API，与 Java/C++/Rust V2 SDK 对齐）与 V1（Milvus.Client，维护模式，仅兼容保留）。通过 NuGet 分发，支持 .NET 8（V2）与 .NET Core 2.1+/Framework 4.6.1+（V1）。README 提供连接示例、8 个递进式教程项目、示例集合，并通过 Microsoft.Extensions.Logging 输出诊断日志（不记录凭据与向量数据）。使用需连接已运行的 Milvus 服务端。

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

- V1/V2 双版本 SDK，V2 与 Java/C++/Rust V2 SDK API 对齐
- NuGet 包分发，dotnet add package 安装
- 8 个教程项目覆盖集合、Schema、索引、DML、DQL、RBAC 等
- V2 日志支持重试与 RPC 失败观测，不记录向量数据

## 适用场景

- 在 .NET 应用中连接 Milvus 做向量数据的增删查
- 按教程从零学习 Milvus 集合、索引与检索操作
- 为 C# 项目接入向量检索能力

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L3: The official C# SDK for Milvus.
> L35: New applications should use `MilvusClientV2`, which provides the current request/response-style API.
> L116: `Milvus.Client` (V1) and `Milvus.Client.V2` (V2) are delivered via the NuGet package manager.

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-csharp 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-02", "2026-12-16", "2026-12-21"]
    y-axis "stars" 138 --> 142
    line [139, 140, 141, 141]
```

2026-11-22 139 → 2026-12-21 141（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `572a5a9a4e9e` · [字段定义](../../DATASET.md)*
