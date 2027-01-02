# uulicom/uuli

⭐ 12 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/uulicom/uuli) · [官网](https://uuli.com) · 组织维护

**本地运行多 AI agent 团队的个人 AI 工作区**

面向 macOS/Windows/Linux 的桌面个人 AI 工作区：从用户选择的来源（文档、浏览器历史、Git 活动）在本机构建可搜索记忆库，支持私有/平衡/全连接三档隐私模式。可混合接入 Claude Code、Codex、Grok Build、Antigravity、ACP agent 及 Ollama/LM Studio 本地模型，支持六窗格 Multi Chat、隔离 Git worktree 中的 agent 团队协作与 diff 审查、跨 agent 共享本地记忆，并通过 MCP 向其他工具提供上下文。桌面端从 GitHub Releases 下载安装，源码构建需 Node 24 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合接入闭源 CLI agent（Claude Code/Codex/Grok Build）与 Ollama/LM Studio 本地模型
- 隔离 Git worktree 中运行 agent 团队，带依赖地图、进度与 token 用量跟踪
- 本机记忆库：PostgreSQL+pgvector（Mac）或 PGlite（Win/Linux），Private 模式关闭 AI 请求
- 本地听写与 Pocket TTS 语音输出；MCP 连接对外提供上下文

## 适用场景

- 在一台机器上并行运行多个 AI agent 并统一审查其改动
- 搜索本机文档、浏览器历史与 Git 活动构建的个人记忆
- 通过 MCP 让自己的 AI 工具读取 Uuli 上下文

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Uuli is a personal AI workspace for **macOS, Windows and Linux**. It builds a searchable memory on your computer fro
> L30: For connected chat, choose an AI profile in setup or **Settings → AI providers**. Uuli works with providers such as
> L41: - **Run a team of agents.** Choose agents and review assignments before starting. Follow the team chat, see depende

## 星数曲线

```mermaid
xychart-beta
    title "uulicom/uuli 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a1468717ac56` · [字段定义](../../DATASET.md)*
