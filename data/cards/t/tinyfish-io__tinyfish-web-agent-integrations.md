# tinyfish-io/tinyfish-web-agent-integrations

⭐ 67 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tinyfish-io/tinyfish-web-agent-integrations) · [官网](https://docs.tinyfish.ai) · 组织维护

**把 TinyFish 网页工具接入各类 AI agent 与自动化工作流的集成集**

为 TinyFish 托管的网页工具提供多平台集成：通过 MCP 工具、SDK 插件、框架包与工作流节点，让 agent 搜索网页、读取页面内容、执行基于目标的浏览器自动化并创建远程浏览器会话。覆盖 Claude/Codex/Grok 等助手、LangChain/LlamaIndex/Pydantic AI 等框架、Dify/n8n 等工作流平台，并含 API 快速开始与示例（n8n 抓取商品价格）。Search 与 Fetch 在每日额度内免费，自动化与浏览器会话消耗 TinyFish wallet 额度。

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

- 提供 Search、Fetch、Web Agent、远程 Browser、Monitoring 五类工具能力
- 覆盖 MCP 客户端、agent 框架包（LangChain/LlamaIndex/Pydantic AI 等）、Dify/n8n 工作流节点
- Fetch 支持 Markdown/HTML/JSON 输出，含 JavaScript 渲染页面
- MCP 工具支持已登录站点的浏览器配置文件保存

## 适用场景

- 让 agent 检索实时网页并获取带来源 URL 的结果
- 给 Web Agent 一个 URL 与目标，自动填表、点击并返回结果
- 在 n8n/Dify 工作流中定期采集网页数据并存入表格或推送通知

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: These integrations let your agents search the web, read pages, and complete tasks in a real browser. TinyFish handle
> L25: ### Agent frameworks

## 星数曲线

```mermaid
xychart-beta
    title "tinyfish-io/tinyfish-web-agent-integrations 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 55 --> 68
    line [56, 57, 59, 60, 62, 64, 65, 66, 67, 67]
```

2026-12-04 56 → 2027-01-02 67（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9d96b2122fe0` · [字段定义](../../DATASET.md)*
