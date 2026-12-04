# cnblogs/dashscope-sdk

⭐ 119 · C# · MIT · 推送 2026-12-03 · [GitHub](https://github.com/cnblogs/dashscope-sdk) · [官网](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore) · 组织维护 · 中文 README

**给 .NET 开发者的非官方 DashScope（百炼）服务 SDK**

由博客园维护的非官方阿里云百炼/DashScope .NET SDK，提供控制台与 ASP.NET Core 两种接入方式，并适配 Microsoft.Extensions.AI 的 IChatClient 接口。覆盖文本生成、多模态、TTS、ASR、图像/视频生成、嵌入、重排、微调、批量任务等 API 目录；内置多模态端点白名单与 AutoSyncModelList 模型列表同步机制，支持区域/业务空间切换、内容巡检头与原始消息回退。README 提示项目处于活跃开发中，小版本也可能有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 DashScopeClient、ASP.NET Core 注入包与 Microsoft.Extensions.AI IChatClient 适配三层接入
- 覆盖文本生成、多模态、TTS、ASR、图像/视频生成、嵌入、重排、微调、模型部署等 API 目录
- 内置多模态端点白名单，支持 AutoSyncModelList 按服务模型列表自动判定端点
- 支持多区域端点、业务空间切换与 X-DashScope-DataInspection 内容巡检配置

## 适用场景

- 在 .NET 项目中调用通义千问等百炼模型做文本生成
- 在 ASP.NET Core 应用中通过依赖注入接入 DashScope
- 用 IChatClient 接口统一调用 Qwen/DeepSeek/Kimi 等模型
- 管理百炼上的微调任务、模型部署与吞吐预留

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: A non-official DashScope (Bailian) service SDK maintained by Cnblogs.
> L53: ### Using `Microsoft.Extensions.AI` Interface
> L189: ## Supported APIs

## 星数曲线

```mermaid
xychart-beta
    title "cnblogs/dashscope-sdk 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-11-01 119 → 2026-12-04 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `41f03e3b93dd` · [字段定义](../../DATASET.md)*
