# haryjo/radar

⭐ 3 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/haryjo/radar) · 个人维护

**AI 求职监控 agent：用 Markdown 描述需求，定时搜索并评分职位**

用户在 .md 文件中以 YAML 头部（cron 计划、最低分、关键词、来源）加自然语言指令描述求职需求，系统按计划运行 LangGraph agent：规划查询、搜索（DuckDuckGo 与 Jobicy/Arbeitnow/RemoteOK/Himalayas 等公开 API）、去重、分诊、抽取结构化职位，并基于 CV 的 RAG（多语言嵌入+BM25+重排）给出 0-100 评分。提供 FastAPI 后端、Next.js 界面、自建 MCP 服务器（9 个工具）、应用状态追踪与 CSV 导出，面向寻找工作并希望自动化筛选的个人求职者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown 文件定义监控：编辑后 1 秒内重新验证与调度
- 7 个 LLM provider 接入，含固定/智能/性能三种路由与自动故障切换
- 自建 MCP 服务器（9 工具、2 资源），可接入 Claude Desktop
- 护栏措施：提示注入过滤、SSRF 防护、PII 脱敏、API key 加密

## 适用场景

- 定时监控多个职位板，只收到新且相关的职位
- 根据我的 CV 对职位自动打分排序
- 追踪投递进度并导出 CSV
- 在 Claude Desktop 里通过 MCP 查询新职位

## 场景标签

`RAG` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **An AI agent that watches job boards for you, driven by plain Markdown files.**
> L29: - **Autonomous agent (LangGraph).** Plans its own queries, searches, triages results before reading,
> L35: - **Seven LLM providers.** Groq, Gemini, Mistral, OpenRouter, Ollama (free options), OpenAI and Claude.

## 星数曲线

```mermaid
xychart-beta
    title "haryjo/radar 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `072ba0eefabd` · [字段定义](../../DATASET.md)*
