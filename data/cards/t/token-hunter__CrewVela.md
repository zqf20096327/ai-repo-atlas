# token-hunter/CrewVela

⭐ 34 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/token-hunter/CrewVela) · [官网](https://github.com/token-hunter/CrewVela/blob/main/docs/downloads.md) · 个人维护 · 中文 README

**多 Agent 桌面工作台：组织 Claude Code 等协作、交接与跟进**

基于 Tauri 2 + React/TypeScript 的本机桌面应用，把 Claude Code、Codex 等 CLI Agent 组织进聊天、Bots 群聊与独立终端三种协作流程，提供 @ 点名、按顺序回复、只读并行问答、共享任务、跨会话搜索、任务模板与项目交接。接入 9 个 Agent 系列，沿用各 Agent 自身的本机安装、账号与模型配置；支持飞书/Telegram/Discord 消息与 GitHub、Firecrawl 等连接器。模型请求仍发送到用户配置的模型服务，本应用不做推理。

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

- 三种协作入口：普通聊天、Bots 群聊、独立 CLI 会话与交接
- 接入 9 个 Agent 系列，各 Agent 沿用本机安装、账号和权限
- Bots 工具箱：跨会话搜索、任务模板、日报、共享任务与漏跑核对
- 飞书/Telegram/Discord 中使用 Bots，内置 GitHub 与多个连接器

## 适用场景

- 让多个编码 Agent 按角色分工：一个实现、一个审查
- 在飞书群里 @ 机器人提问并接收流式回复
- 用任务模板和共享任务清单跟进发布流程
- 跨会话搜索历史消息并复用常用指令

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: 在桌面上用 Claude Code、Codex 等 Agent 协作。把常用角色组进 Bots 群聊，分派任务、查看执行结果，也能在飞书群里直接提问。
> L18: 在 **多 Agent 聊天**中切换主 Agent，或请多位成员按顺序回复、进行只读并行问答。在 **Bots** 中搜索历史消息、复用任务模板、查看日报，或用群聊共享任务清单跟进分工。独立终端提供跨会话通信和工作交接。各 Ag
> L206: **模型请求在哪里运行？** 请求发送到你为对应 Agent 配置的模型服务。CrewVela 是本机桌面工作台，不代表模型离线推理。

## 星数曲线

```mermaid
xychart-beta
    title "token-hunter/CrewVela 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 35
    line [26, 28, 29, 30, 32, 33, 34, 34]
```

2026-12-04 26 → 2027-01-02 34（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c3152847a1ea` · [字段定义](../../DATASET.md)*
