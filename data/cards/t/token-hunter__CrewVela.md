# token-hunter/CrewVela

⭐ 32 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/token-hunter/CrewVela) · [官网](https://github.com/token-hunter/CrewVela/blob/main/docs/downloads.md) · 个人维护 · 中文 README

**多 Agent 桌面工作台：组织 Claude Code、Codex 等协作**

基于 Tauri 2、React 与 TypeScript 的本机桌面应用，将 Claude Code、Codex 等 9 个 Agent 系列接入统一工作台，提供普通聊天、Bots 群聊、独立 CLI 会话三种协作流程，附跨会话搜索、任务模板、日报、共享任务、项目交接等管理功能。各 Agent 沿用本机已有安装、账号与权限机制，模型请求发往用户自行配置的模型服务；当前提供 Windows 安装包与 macOS Apple Silicon DMG，Linux 与 Intel Mac 未完成验收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接入 9 个 Agent 系列（Claude Code、Codex、Google Antigravity、Kimi Code 等），支持独立终端/聊天/Bots 三种形态
- Bots 群聊支持 @ 点名、按顺序回复与只读并行问答
- 跨会话搜索、任务模板、Bot 日报、共享任务与项目交接
- 集成飞书/Telegram/Discord 即时通信，以及 GitHub、Firecrawl、MiniMax、ComfyUI 等连接器

## 适用场景

- 把代码审查、项目简报等常用角色组进群聊分工协作
- 让 Claude Code 实现、Codex 审查，跨会话交换结果
- 在飞书群里 @ 机器人提问或设置定时提醒
- 用任务模板与共享任务清单跟进发布流程

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: 在桌面上用 Claude Code、Codex 等 Agent 协作。把常用角色组进 Bots 群聊，分派任务、查看执行结果，也能在飞书群里直接提问。
> L18: 在 **多 Agent 聊天**中切换主 Agent，或请多位成员按顺序回复、进行只读并行问答。在 **Bots** 中搜索历史消息、复用任务模板、查看日报，或用群聊共享任务清单跟进分工。独立终端提供跨会话通信和工作交接。各 Ag
> L112: 当前提供 9 个 Agent 系列的接入。实际可用性取决于 CLI、适配器、账号与模型配置。

## 星数曲线

```mermaid
xychart-beta
    title "token-hunter/CrewVela 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-24", "2026-12-26"]
    y-axis "stars" 12 --> 33
    line [13, 17, 22, 23, 25, 26, 28, 29, 30, 32, 32]
```

2026-11-27 13 → 2026-12-26 32（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9218a8312470` · [字段定义](../../DATASET.md)*
