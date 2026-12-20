# Mingye-Lu/AgenticCrawler

⭐ 23 · Rust · MIT · 推送 2026-11-12 · [GitHub](https://github.com/Mingye-Lu/AgenticCrawler) · 个人维护

**给开发者的浏览器自动化 Agent：自然语言描述即得结构化数据**

acrawl 是单个 Rust 二进制的浏览器自动化 Agent，支持导航、点击、抓取，并将网络流量、控制台错误、性能分析、无障碍审计等 DevTools 能力作为 Agent 工具暴露。运行时循环从 25 个 LLM 提供方流式获取推理，调用 43 个工具；可将抓取过程保存为 JSON 确定性脚本，以无模型调用方式重放。内置 MCP 服务器，可被 Claude Code、Cursor 等 MCP 客户端驱动，也可将其他 MCP 服务器接入为其工具。浏览器功能需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Rust 二进制，43 个工具、25 个 LLM 提供方
- Agent 可观测网络、控制台、性能与无障碍信息以调试页面
- 抓取保存为确定性 JSON 脚本，重放无需 LLM 调用
- 内置 MCP 服务器，双向 MCP（消费与暴露）

## 适用场景

- 用一句自然语言描述从网站上抽取结构化字段
- 让 Agent 排查本地页面哪些请求失败及原因
- 填写表单、走完登录后的操作流程
- 将一次性抓取固化为 cron/CI 中免费重放的脚本

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Browser automation agent that acts and observes. Navigate, click, and extract — or inspect network traffic, debug c
> L23:  acrawl architecture: the TUI, one-shot prompt, and MCP entry points feed a runtime turn loop that streams from an 
> L29: acrawl reads the goal, opens the site, works out the pagination and hands back JSON. Along the way the agent can wa

## 星数曲线

```mermaid
xychart-beta
    title "Mingye-Lu/AgenticCrawler 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-29", "2026-12-04", "2026-12-10", "2026-12-20"]
    y-axis "stars" 17 --> 24
    line [18, 20, 21, 22, 23, 23]
```

2026-11-21 18 → 2026-12-20 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7217f209d084` · [字段定义](../../DATASET.md)*
