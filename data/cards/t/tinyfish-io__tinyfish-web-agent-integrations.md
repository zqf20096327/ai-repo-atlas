# tinyfish-io/tinyfish-web-agent-integrations

⭐ 64 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tinyfish-io/tinyfish-web-agent-integrations) · [官网](https://docs.tinyfish.ai) · 组织维护

**把 TinyFish 网页工具接入 AI agent 与自动化工作流的集成库**

TinyFish 官方维护的集成仓库：为 Claude、Grok、Kiro、OpenClaw 等 AI 助手/编码 agent 提供 hosted MCP 工具与技能，为 Mastra、LangChain、Pydantic AI、LlamaIndex 等 agent 框架提供 Search/Fetch/Web Agent/Browser 工具包，并为 Dify、n8n、Convex 提供插件节点。底层能力由 TinyFish 托管服务完成：网页搜索、页面内容读取（含 JS 渲染）、给定 URL 和目标的浏览器自动化任务、远程浏览器会话与定时监控。Search/Fetch 每日免费额度内可用，自动化与浏览器会话消耗 TinyFish 账户余额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 AI 助手、agent 框架、后端与工作流平台四类集成目标
- 提供 Search、Fetch、Web Agent、远程 Browser、定时监控五类工具
- MCP 工具支持已登录站点的浏览器 profile 保存
- n8n/Dify/Convex 可作为工作流节点调用

## 适用场景

- 给 agent 框架添加实时网页搜索与页面抓取工具
- 在 n8n/Dify 工作流中自动采集网页数据并写入表格
- 用目标描述驱动浏览器完成表单填写等站点任务

## 场景标签

`浏览器自动化` `工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: These integrations let your agents search the web, read pages, and complete tasks in a real browser. TinyFish handle
> L24: ### Agent frameworks
> L41: ### Workflow platforms

## 星数曲线

```mermaid
xychart-beta
    title "tinyfish-io/tinyfish-web-agent-integrations 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-24"]
    y-axis "stars" 51 --> 65
    line [52, 53, 54, 55, 56, 57, 59, 60, 62, 64, 64]
```

2026-11-25 52 → 2026-12-24 64（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b961745dbaad` · [字段定义](../../DATASET.md)*
