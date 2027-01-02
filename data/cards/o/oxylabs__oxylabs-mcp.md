# oxylabs/oxylabs-mcp

⭐ 112 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/oxylabs/oxylabs-mcp) · [官网](https://oxylabs.io/) · 组织维护

**给 AI 助手接入网页抓取能力的 MCP 服务器**

基于 Model Context Protocol 的服务器，在 AI 模型与网页之间提供桥梁：抓取任意 URL、渲染 JavaScript 重页面、将 HTML 清洗为 Markdown、处理 CAPTCHA，并经覆盖 195+ 国家/地区的代理池访问受地域限制的网页数据。提供 universal/google_search/amazon_search/amazon_product 四个工具，支持托管实例（免安装）与本地运行（uvx 或本地克隆）两种方式，凭据经环境变量或请求头传入，适配任意 MCP 客户端。基于 Oxylabs Web Scraper API，需其账号凭据。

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

- 四个 MCP 工具：任意 URL 抓取、Google 搜索、Amazon 搜索与商品页提取
- 无头浏览器渲染 JavaScript，可选 Mobile/Desktop 视口模拟
- HTML 自动清洗并转换为 Markdown，支持 Google/Amazon 等结构化解析器
- 托管实例（mcp.oxylabs.io/mcp）免安装，或经 uvx/本地克隆自托管

## 适用场景

- 在 AI 助手内读取任意网页并让其总结内容
- 以结构化 JSON 获取 Google 搜索与 Amazon 商品数据
- 把清洗后的网页文本喂给提示词或向量数据库
- 访问有地域限制的页面内容

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L31: The Oxylabs MCP server provides a bridge between AI models and the web. It enables them to scrape any URL, render J
> L33: It is built on the Model Context Protocol (MCP), the open standard for connecting AI assistants to external tools a

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/oxylabs-mcp 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 105 --> 113
    line [106, 107, 111, 112, 112]
```

2026-12-04 106 → 2027-01-02 112（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9cb7d43e40be` · [字段定义](../../DATASET.md)*
