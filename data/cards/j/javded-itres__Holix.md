# javded-itres/Holix

⭐ 20 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/javded-itres/Holix) · [官网](https://holix-agent.ru) · 组织维护 · 中文 README

**自学习 AI 代理运行时：持久记忆、技能复用、MCP、CLI/TUI 与消息渠道**

以 Python 包发布的开源代理框架：工具调用覆盖文件、shell、网络、代码执行与可选浏览器；记忆层用 SQLite 存对话并用 ChromaDB 做语义检索；技能以 markdown 定义，支持自动生成与从 ClawHub/Hermes/Claude 插件目录获取；可为每个代理分配 MCP 服务器。提供 TUI、单次运行、API 网关等接口，支持 Telegram 与 MAX 消息渠道，含命令白名单、速率限制等安全机制。多用户团队场景指向云版或自托管 Studio（非 MIT 部分）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久记忆：SQLite 会话 + ChromaDB 语义检索
- markdown 技能自动生成与 Hub 目录（ClawHub/Hermes/Claude 插件）
- 多模型后端：Ollama、LiteLLM、OpenAI、Groq 及任意 OpenAI 兼容 API
- TUI/CLI/网关三种接口，支持 Telegram 与 MAX 渠道接入

## 适用场景

- 在终端里让代理执行文件、shell 与代码类任务
- 让代理积累成功任务经验形成可复用技能
- 通过 Telegram/MAX 把代理接入聊天渠道
- 本地部署单用户 IDE（Studio CE）与代理协作

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L58: - **Tool calling** — files, shell, web, code execution, optional Playwright browser tools
> L62: - **Multi-provider** — Ollama, LiteLLM, OpenAI, Groq, and any OpenAI-compatible API
> L63: - **Interfaces** — `holix tui`, `holix chat-command`, `holix run`, `holix gateway`

## 星数曲线

```mermaid
xychart-beta
    title "javded-itres/Holix 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9451ad8c04b2` · [字段定义](../../DATASET.md)*
