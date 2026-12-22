# samnodehi/n8n-nodes-duckduckgo

⭐ 19 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/samnodehi/n8n-nodes-duckduckgo) · [官网](https://www.npmjs.com/package/n8n-nodes-duckduckgo-search) · 个人维护

**给 n8n 用户的 DuckDuckGo 搜索社区节点：网页/图片/新闻/视频四类搜索**

面向 n8n 工作流的社区节点，接入 DuckDuckGo 公开搜索端点，提供 Web、图片、新闻、视频四种搜索，以及页面正文提取、Instant Answer、搜索建议等操作。无需 API key 或注册；可挂载到 n8n AI Agent 节点作为工具使用。内置对 DuckDuckGo HTTP 202 人机验证页的识别与本地约一分钟的退避，数据中心/云 IP 易触发限流；结果 URL 去除广告追踪参数，按操作类型输出统一字段结构。通过 n8n 界面或 npm 安装。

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

- Web/图片/新闻/视频四种搜索操作，另含页面提取、Instant Answer、搜索建议
- 无需 API key 与注册，直连 DuckDuckGo 公开端点
- 识别 HTTP 202 人机验证页并本地退避约一分钟，空数组仅表示无结果
- AI Agent 兼容（usableAsTool: true），结果 URL 去除追踪参数

## 适用场景

- 在 n8n 工作流中加入免费网页搜索节点
- 给 n8n AI Agent 挂接搜索工具读取网页内容
- 自动化流程中抓取新闻、图片或视频结果

## 场景标签

`工作流自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L28: - **AI Agent compatible**: Works as a tool in n8n AI Agent workflows (`usableAsTool: true`)
> L46: - **Works as an n8n AI Agent tool** — attach it to any Agent node; no extra setup needed

## 星数曲线

```mermaid
xychart-beta
    title "samnodehi/n8n-nodes-duckduckgo 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `faf6f63529b8` · [字段定义](../../DATASET.md)*
