# tinyfish-io/tinyfish-cookbook

⭐ 2,372 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tinyfish-io/tinyfish-cookbook) · [官网](https://tinyfish.ai) · 组织维护

**为开发者提供基于 TinyFish web agent 的示例应用与配方集**

TinyFish（面向 AI agent 的 web 接入层）官方示例仓库：收录 REST API、MCP Server、CLI、SDK（Python/TypeScript）、Agent Skill 等接入方式说明，以及按购物、旅行、市场研究、教育、开发工具等领域分类的数十个独立示例项目，另含 n8n 工作流 JSON 与 hackathon/bounty 获奖作品集。使用需在 agent.tinyfish.ai 注册获取 API key；Search 与 Fetch 端点免费，Agent 与 Browser 端点按量计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个分层端点：Search（结构化搜索）、Fetch（URL 转干净 markdown）、Agent（自然语言多步浏览器流程）、Browser（托管云浏览器）
- REST API、MCP Server、CLI、Python/TypeScript SDK、Agent Skill 多种接入方式
- 按领域分类的数十个独立示例项目与 n8n 工作流
- Search 与 Fetch 端点免费，含代理轮换与隐身配置

## 适用场景

- 为无法提供 API 的网站构建 agent 数据采集流程
- 参考示例项目学习 web agent 应用的搭建方式
- 通过 MCP Server 在 Claude Code、Cursor 等客户端中使用 web 搜索与抓取

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L22: Welcome to the **TinyFish Cookbook!** A growing collection of recipes, demos, and automations built on TinyFish — t
> L34: |**Agent**|Provide a URL and a natural-language goal. The agent navigates, acts, and returns clean JSON.|Multi-step
> L110: pip install tinyfish              # Python

## 星数曲线

```mermaid
xychart-beta
    title "tinyfish-io/tinyfish-cookbook 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2330 --> 2375
    line [2334, 2333, 2336, 2337, 2341, 2343, 2344, 2345, 2347, 2348, 2350, 2352, 2358, 2359, 2360, 2361, 2364, 2365, 2369, 2371, 2372, 2372]
```

2026-11-22 2,334 → 2026-12-21 2,372（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `15eddf3e70cc` · [字段定义](../../DATASET.md)*
