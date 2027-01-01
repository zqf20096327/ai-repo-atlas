# airtaxi/LidGuard

⭐ 13 · C# · MIT · 推送 2026-12-24 · [GitHub](https://github.com/airtaxi/LidGuard) · [官网](https://www.nuget.org/packages/lidguard) · 个人维护

**合盖后让本地 AI 编码 agent 会话继续运行并按时休眠的工具**

LidGuard 是一个电源管理 CLI（.NET NativeAOT 全局工具），面向本地运行的 AI 编码 agent：追踪 Codex、Claude Code、GitHub Copilot CLI、OpenCode 的会话，在受保护工作期间临时阻止空闲睡眠与合盖睡眠，结束后自动恢复原系统电源策略或转入睡眠/休眠。提供 hook 与 MCP 集成、WSL 内 provider 回调 Windows 运行时的通道、Web Push 通知服务器，以及 SoftLock、非活动超时、高温紧急休眠等安全控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 追踪四个 provider（Codex/Claude Code/Copilot CLI/OpenCode）的会话并做 agent 感知的防睡眠
- 合盖保护结束后自动恢复原 OS 电源策略，可配置睡眠/休眠
- Windows-WSL hook/MCP 安装，WSL 内 provider 无需重复安装
- ask-before-sleep：可通过手机/浏览器回复以延续会话

## 适用场景

- 合上笔记本让长时间编码 agent 任务继续跑
- 任务结束后自动睡眠/休眠避免耗电
- 从手机回复 agent 的最后追问而不开盖

## 场景标签

 · 领域:开发工具/电源管理

## 证据(README 行号)

> L10: LidGuard lets long-running local AI coding agents keep working after you close your laptop lid. It tracks Codex, Cl
> L28: Generic keep-awake tools are good at preventing idle sleep, but they are not built around the moment you want to cl
> L135: LidGuard is a power-management helper, not a guarantee that a laptop is safe to leave unattended in every environm

## 星数曲线

```mermaid
xychart-beta
    title "airtaxi/LidGuard 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fd4c4b9b8c78` · [字段定义](../../DATASET.md)*
