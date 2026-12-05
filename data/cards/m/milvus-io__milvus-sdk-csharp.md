# milvus-io/milvus-sdk-csharp

⭐ 140 · C# · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/milvus-io/milvus-sdk-csharp) · 组织维护

**给 .NET 开发者提供 Milvus 向量数据库的官方客户端 SDK**

Milvus 官方 C# SDK，包含 V1（Milvus.Client，维护模式）与 V2（Milvus.Client.V2，当前版本）两代 API。通过 NuGet 分发，覆盖集合创建、Schema、索引、DML/DQL、数据库与 RBAC 等操作；V2 支持文本嵌入函数、Large TopK、快照、RLS、外部集合与 BM25 相关功能（v3.0.0 起部分破坏性变更）。支持 .NET 8（V2）及 .NET Core 2.1+/Framework 4.6.1+（V1），仓库内含 8 个递进式教程项目、示例代码与 V1 Jupyter notebooks，依赖外部运行的 Milvus 服务器（默认 localhost:19530）。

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

- V1/V2 两代客户端 API，V2 与 Java/C++/Rust V2 SDK 对齐
- NuGet 分发：dotnet add package Milvus.Client.V2
- 8 个递进式教程项目（Quickstart 到 RBAC）与示例程序
- 基于 Microsoft.Extensions.Logging 的 SDK 诊断日志

## 适用场景

- 在 .NET 应用中连接并操作 Milvus 向量数据库
- 对 Milvus 执行向量插入、索引构建与搜索/查询
- 按教程从入门到进阶学习 Milvus C# 客户端开发

## 场景标签

 · 领域:数据库/向量检索基础设施

## 证据(README 行号)

> L3: The official C# SDK for Milvus.
> L20: |**V2** — `Milvus.Client.V2`|`Milvus.Client.V2.dll`|Current; request/response DTO API aligned with the Java/C++/Rus
> L35: New applications should use `MilvusClientV2`, which provides the current request/response-style API.

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus-sdk-csharp 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-02", "2026-12-05"]
    y-axis "stars" 137 --> 141
    line [139, 138, 139, 140, 140]
```

2026-11-02 139 → 2026-12-05 140（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d3637d209185` · [字段定义](../../DATASET.md)*
