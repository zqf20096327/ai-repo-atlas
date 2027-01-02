# ltlkong/NullReader

⭐ 220 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/ltlkong/NullReader) · 个人维护 · 中文 README

**给开发者和 AI Agent 用的网页抓取与 Web 转 API 平台**

Rust 编写的分布式网页数据采集平台，提供三个入口：Playground 抓取服务（scrape、crawl、map、search、batch、文件解析，输出 Markdown/HTML/表格/截图）、Web to API（AI Agent 打开页面、找出背后请求并保存为 JSON 端点）、Automations（定时监控页面变化并通过 webhook 通知）。架构上规划器记忆每个站点的抓取路径，按服务拆分可独立扩展。通过 MCP 供 AI 客户端接入；部署需 Docker Compose（cgroup v2），默认网关与 Studio 仅监听本机且无登录鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 可自动分析站点并生成 JSON API 端点
- MCP 接口供 Claude、Codex 等 AI 客户端调用抓取服务
- 无需选择器的页面数据监控，定时运行并对比变更
- 轻量抓取优先，Chromium 仅用于需要的页面

## 适用场景

- 把网站封装成 JSON API 给自己的应用或 AI 调用
- 定时监控页面列表变化并通过 webhook 接收通知
- 让 Claude/Codex 等客户端通过 MCP 直接抓取网页

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Scrape any page, turn websites into APIs, and watch what changes: by API, in Studio, or from your AI.
> L74: claude mcp add --transport http nullreader http://127.0.0.1:8088/mcp

## 星数曲线

```mermaid
xychart-beta
    title "ltlkong/NullReader 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 218 --> 221
    line [219, 220, 220]
```

2026-12-31 219 → 2027-01-02 220（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d3a48d888a19` · [字段定义](../../DATASET.md)*
