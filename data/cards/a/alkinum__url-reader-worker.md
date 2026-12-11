# alkinum/url-reader-worker

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-07-18 · [GitHub](https://github.com/alkinum/url-reader-worker) · 个人维护

**供 AI Agent 读取网页的 Cloudflare Worker（类似 jina reader）**

一个可部署到 Cloudflare Workers 的 URL 读取服务，供 AI Agent 获取对模型友好的网页内容。通过查询参数控制输出模式：可读 Markdown、纯文本、流式原始响应或清洗后的渲染 HTML；基于浏览器渲染（Puppeteer）与 Cloudflare Durable Objects/KV 实现会话与缓存管理，支持媒体链接保留策略与可选 auth key 鉴权。需要 Worker 付费计划以启用浏览器能力，README 提醒需自行配置 WAF 防滥用。部署使用 npm run deploy:all。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输出 Markdown / 纯文本 / 原始流 / 渲染 HTML 四种模式
- 浏览器渲染 + 可配置的缓存与超时环境变量
- 可选 AUTH_KEY 鉴权与 Cloudflare WAF 防滥用建议
- 一条命令部署私有 parser 与公共 reader 两个 Worker

## 适用场景

- 为 LLM Agent 或 RAG 流水线抓取并清洗网页内容
- 自托管替代方案获取对模型友好的页面 Markdown
- 按需保留页面中的视频/音频媒体链接

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: An URL reader like `jina-ai/reader` for AI Agents which can be deployed very easily as a Cloudflare Worker.
> L15: This deploys the private `url-reader-parser` Worker first, then the public reader Worker. Wrangler also provisions 

## 星数曲线

```mermaid
xychart-beta
    title "alkinum/url-reader-worker 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-10 28 → 2026-12-11 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `38f4d7bdb9a4` · [字段定义](../../DATASET.md)*
