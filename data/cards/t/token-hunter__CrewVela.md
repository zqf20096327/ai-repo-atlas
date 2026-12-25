# token-hunter/CrewVela

⭐ 32 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/token-hunter/CrewVela) · [官网](https://github.com/token-hunter/CrewVela/blob/main/docs/downloads.md) · 个人维护 · 中文 README

**桌面多 Agent 协作工作台：组织 Claude Code 等 CLI 协同干活**

基于 Tauri 2（React/TypeScript）的桌面应用，将 Claude Code、Codex 等 9 个 Agent 系列接入统一工作台，提供普通聊天、Bots 群聊、独立 CLI 会话三种协作方式，附带跨会话搜索、任务模板、Bot 日报、共享任务、会话交接、MCP 与 Skills 批量管理。模型请求沿用各 Agent 自身的账号与模型配置，本机不承担推理；Windows 提供 NSIS 安装包，macOS 提供 Apple Silicon DMG。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 个 Agent 系列接入，支持独立终端、聊天、Bots 三种形态
- Bots 群聊支持 @ 点名、按顺序回复、只读并行问答
- 内置飞书/Telegram/Discord 集成与 13 个连接器（GitHub、Firecrawl 等）
- 多 Agent 的 MCP 与 Skills 批量管理与部署

## 适用场景

- 让实现与审查两个 Agent 在群聊里分工协作
- 在飞书群里 @ 机器人提问并跟踪任务进度
- 搜索历史会话并复用常用任务指令模板
- 跨 Agent 交接项目并保留项目记忆

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: 在桌面上用 Claude Code、Codex 等 Agent 协作。把常用角色组进 Bots 群聊，分派任务、查看执行结果，也能在飞书群里直接提问。
> L112: 当前提供 9 个 Agent 系列的接入。实际可用性取决于 CLI、适配器、账号与模型配置。
> L128: CrewVela 沿用各 Agent 自己的账号、订阅和模型配置。打开「设置 → 智能体 → Runtime」可管理 CLI 的启用状态、默认启动模式、排序、安装和版本。详见 CLI 安装与版本管理和使用手册。

## 星数曲线

```mermaid
xychart-beta
    title "token-hunter/CrewVela 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 12 --> 33
    line [13, 17, 22, 23, 25, 26, 28, 29, 30, 32, 32]
```

2026-11-27 13 → 2026-12-25 32（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `79db58fb76e3` · [字段定义](../../DATASET.md)*
