# cnblogs/dashscope-sdk

⭐ 119 · C# · MIT · 推送 2026-11-29 · [GitHub](https://github.com/cnblogs/dashscope-sdk) · [官网](https://www.nuget.org/packages/Cnblogs.DashScope.AspNetCore) · 组织维护 · 中文 README

**为 .NET 开发者提供的非官方 DashScope（百炼）服务 SDK**

由博客园（Cnblogs）维护的非官方 DashScope（百炼）服务 SDK，以 NuGet 包形式提供三个发行版：控制台应用包、ASP.NET Core 依赖注入包，以及适配 Microsoft.Extensions.AI IChatClient 接口的包。覆盖文本生成、多模态、语音识别/合成、图像/视频/3D 生成、嵌入、重排、批量调用等 API，并处理区域/业务空间端点切换、多模态与文本 API 端点白名单映射、内容安检请求头等功能。维护者声明项目处于活跃开发中，minor 版本也可能出现破坏性变更。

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

- 三个 NuGet 包分别面向控制台、ASP.NET Core 与 Microsoft.Extensions.AI 接口
- 覆盖文本生成、多模态、TTS/ASR、图像/视频/3D 生成、嵌入与重排等 API
- 支持北京/新加坡/香港等多个区域端点与业务空间 workspace 切换
- 内置多模态端点白名单映射，并支持 AutoSyncModelList 按服务模型列表动态判定

## 适用场景

- 在 .NET 应用中调用阿里云百炼的通义千问等模型 API
- 在 ASP.NET Core 中通过依赖注入接入 DashScope 客户端
- 用 IChatClient 接口统一调用文本/多模态模型并做工具调用
- 为 TTS、流式 ASR、视频生成等场景接入百炼服务

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L9: A non-official DashScope (Bailian) service SDK maintained by Cnblogs.
> L17: Install NuGet package `Cnblogs.DashScope.Sdk`
> L189: ## Supported APIs

## 星数曲线

```mermaid
xychart-beta
    title "cnblogs/dashscope-sdk 星数(近 2 点)"
    x-axis ["2026-10-28", "2026-11-30"]
    y-axis "stars" 118 --> 120
    line [119, 119]
```

2026-10-28 119 → 2026-11-30 119（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ad2ec76e05f4` · [字段定义](../../DATASET.md)*
