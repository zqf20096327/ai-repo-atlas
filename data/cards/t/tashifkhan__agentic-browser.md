# tashifkhan/agentic-browser

⭐ 14 · Python · GPL-3.0 · 推送 2026-11-21 · [GitHub](https://github.com/tashifkhan/agentic-browser) · [官网](https://tashif.codes/agentic-browser) · 个人维护

**AI agent 浏览器扩展：在真实浏览器中规划并执行网页自动化任务**

浏览器扩展形式的自托管 agent：side panel 读取实时 DOM，生成计划、点击输入并自查执行结果；通过 FastAPI 后端运行 agents、工具与记忆层，记忆用 Postgres、Neo4j、OpenSearch 三个数据库。模型层按请求切换，支持自带 API key 或复用 Claude/ChatGPT/Google AI/opencode 订阅。附带 MCP server 供编码 agent 驱动浏览器、Telegram bot 远程下发任务、语音输入输出与调试控制台。自动化在登录表单、验证码与权限提示处停止交还控制；仅支持 macOS 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读 DOM→规划→执行→自查的多步网页自动化循环
- 模型无关：Gemini/OpenAI/Anthropic/DeepSeek/OpenRouter/Ollama/vLLM 兼容接口均可接入
- MCP server 让 Claude Code/Codex/Cursor 等驱动真实浏览器
- 本地 Whisper 语音输入与长对话摘要压缩机制

## 适用场景

- 让 agent 替我完成多步网页操作并自行核验结果
- 用 Claude Code 通过 MCP 驱动我的真实 Chrome 登录态
- 出门在外用 Telegram bot 让家里的浏览器跑任务
- 截图发给它问页面/视频/仓库的问题

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: a browser extension that does stuff on the page instead of just talking about it. it plans, clicks, types and checks
> L17: - a side panel that reads the live dom, writes a plan, acts on the page, then looks again to see if it actually wor
> L26:  Architecture: the side panel talks to the FastAPI backend over HTTP and SSE. The backend runs the agents, tools, m

## 星数曲线

```mermaid
xychart-beta
    title "tashifkhan/agentic-browser 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5e8e3519ac14` · [字段定义](../../DATASET.md)*
