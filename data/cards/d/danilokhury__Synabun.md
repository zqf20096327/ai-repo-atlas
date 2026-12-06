# danilokhury/Synabun

⭐ 77 · JavaScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/danilokhury/Synabun) · [官网](https://synabun.ai) · 个人维护

**自托管的 AI 编码工具持久记忆 MCP 服务器与工作区**

SynaBun 是一个开源、自托管的持久记忆 MCP 服务器加本地 AI 工作区，面向使用 Claude Code、Codex CLI、OpenCode 等编码 agent 的开发者：跨会话、跨项目保存并召回工作上下文，数据存于本机单个 SQLite 文件，无需账号、云服务或 API key。核心机制包括关键词与语义混合检索（本地嵌入模型，可选）、MCP 工具（remember/recall/reflect/forget 等）、规则与 hooks 自动注入记忆，以及 Neural Interface 本地 web 界面（记忆 3D 地图、终端、文件浏览器、Assistant 协调多 agent）。限制：不含模型访问，需用户自备编码工具账号；界面无登录且监听全网卡，文档要求勿暴露端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨会话持久记忆存于本机单个 SQLite 文件，无账号无云服务
- MCP 服务器提供 remember/recall/reflect/forget 等记忆工具，任意 MCP 客户端可用
- 一键接入 Claude Code/Codex CLI/Gemini CLI/OpenCode，hooks 自动召回与保存
- Neural Interface 提供 3D 记忆地图、多 agent 侧面板、任务模板与定时自动化

## 适用场景

- 让编码 agent 在新会话中记得上次会话的决定和修复
- 在本地界面中浏览、编辑、删除 AI 工具记住的内容
- 把一个任务委派给多个编码 agent 并行执行并共享同一份记忆
- 把常用任务存为模板按计划循环运行

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L16: **SynaBun is an open-source, self-hosted AI workspace and persistent memory MCP server: SynaBun Assistant coordinat
> L86: - **An MCP server.** It gives your AI tool the memory tools: `remember`, `recall`, `reflect`, `forget`, `restore` a

## 星数曲线

```mermaid
xychart-beta
    title "danilokhury/Synabun 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-12", "2026-11-13", "2026-11-28", "2026-12-05", "2026-12-06"]
    y-axis "stars" 69 --> 78
    line [70, 73, 75, 76, 77, 77]
```

2026-11-06 70 → 2026-12-06 77（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `625a66f41d68` · [字段定义](../../DATASET.md)*
