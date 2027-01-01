# zbndev/tidemark

⭐ 64 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zbndev/tidemark) · [官网](https://tidemark.zbndev.com) · 个人维护

**Linux/Windows 桌面应用：追踪 AI 订阅与 API 配额余量**

Tidemark 是基于 Rust 与 Slint 的桌面应用，追踪 59 个 AI 服务商的订阅与 API key 配额用量。支持同一服务商多账户各建卡片、低额与重置通知、用量历史图表；Linux 提供 tidemarkctl CLI 以 JSON 输出并内置 Waybar 模块。凭证存于系统 keyring，无遥测。凭账户登录、粘贴 API key、浏览器登录或插件（.tidemark-provider 文件 + 沙箱 Lua）接入未列出的服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 59 个服务商的用量读取，未列出的可通过插件文件添加
- 多账户管理，每个账户独立卡片与历史用量图表
- Linux 的 tidemarkctl CLI 提供 JSON 输出与内置 Waybar 集成
- 凭证保存于系统 keyring（Secret Service / Credential Manager），无遥测

## 适用场景

- 在桌面集中查看多个 AI 订阅与 API key 的剩余配额
- 配额将耗尽或重置时收到通知
- 通过 Waybar 面板或脚本实时读取配额余量
- 用插件接入清单外服务商的用量接口

## 场景标签

 · 领域:开发工具/AI 服务监控

## 证据(README 行号)

> L13: Tidemark is a desktop app for Linux and Windows that tracks the usage limits of your AI
> L193: ## Supported providers
> L254: `tidemarkd` does the polling and `tidemark` is the window. The window never talks to a

## 星数曲线

```mermaid
xychart-beta
    title "zbndev/tidemark 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 62 --> 65
    line [63, 64, 64]
```

2026-12-03 63 → 2027-01-01 64（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d41417bb46f4` · [字段定义](../../DATASET.md)*
