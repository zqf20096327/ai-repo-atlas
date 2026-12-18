# oxylabs/oxylabs-mcp

⭐ 106 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/oxylabs/oxylabs-mcp) · [官网](https://oxylabs.io/) · 组织维护

**为 AI 助手提供网页抓取能力的 MCP 服务器**

基于 Model Context Protocol 的服务器，充当 AI 模型与网页之间的桥接：支持抓取任意 URL、渲染 JavaScript 页面、将 HTML 清理为 Markdown、抓取 Google/Amazon 结果并解析为结构化 JSON，并提供 AI Studio 系列工具（AI 抓取、爬取、浏览器 Agent、搜索、站点映射）共 10 个工具。使用需 Oxylabs API 凭据；可通过托管实例（免安装）或 uvx 本地运行。Web Scraper API 工具目前仅面向现有客户，新集成指向其 Web API MCP 仓库。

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

- 10 个 MCP 工具：通用抓取、Google/Amazon 抓取、AI 抓取/爬取/浏览器 Agent/搜索/站点映射
- HTML 自动清理转 Markdown，可选结构化 JSON 解析
- 托管服务器（mcp.oxylabs.io/mcp）免安装，或本地 uvx/HTTP 自托管
- 195+ 国家代理 IP 轮换与 CAPTCHA 管理

## 适用场景

- 在 AI 助手内读取任意网页并喂给 LLM 或向量库
- 获取 Google/Amazon 搜索与商品数据的结构化 JSON
- 按提示词驱动真实浏览器完成导航与表单操作
- 抓取地理受限页面内容

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L31: The Oxylabs MCP server provides a bridge between AI models and the web. It enables them to scrape any URL, render J
> L33: It is built on the Model Context Protocol (MCP), the open standard for connecting AI assistants to external tools a
> L177: MCP_TRANSPORT=streamable-http MCP_HOST=0.0.0.0 MCP_PORT=8000 uvx oxylabs-mcp

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/oxylabs-mcp 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-12-02", "2026-12-18"]
    y-axis "stars" 104 --> 107
    line [106, 105, 106, 106]
```

2026-11-19 106 → 2026-12-18 106（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8f75f43e8468` · [字段定义](../../DATASET.md)*
