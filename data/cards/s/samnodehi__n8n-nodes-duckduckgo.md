# samnodehi/n8n-nodes-duckduckgo

⭐ 19 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/samnodehi/n8n-nodes-duckduckgo) · [官网](https://www.npmjs.com/package/n8n-nodes-duckduckgo-search) · 个人维护

**给 n8n 工作流接入 DuckDuckGo 搜索的社区节点**

n8n 社区节点，封装 DuckDuckGo 公开搜索端点，提供 Web/图片/新闻/视频四类搜索以及页面正文提取、Instant Answer、搜索联想等操作，无需 API key。作为 n8n AI Agent 的工具使用（usableAsTool），可让模型填充查询参数。针对 DuckDuckGo 的 IP 限流做了识别与本地退避（约一分钟），返回空数组仅代表确实无结果。仅支持自托管 n8n，界面安装需 n8n ≥1.93.0；n8n 3 需设置 N8N_UNVERIFIED_PACKAGES_ENABLED 变量，旧版本需手动 npm 安装。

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

- Web/图片/新闻/视频四类搜索与页面正文提取、Instant Answer、搜索联想操作
- 可挂载为 n8n AI Agent 工具，模型自动填 query
- 识别 IP 限流的人机验证页并本地退避约一分钟，区分无结果与被拦截
- 结果 URL 剥离 utm_* 等广告跟踪参数

## 适用场景

- 在 n8n 自动化工作流中检索网页、新闻或图片
- 为 n8n AI Agent 提供联网搜索与读网页工具
- 搭建无需注册付费搜索 API 的自托管搜索节点

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: An n8n community node for DuckDuckGo search. Search the web, find images, discover news, and explore videos — no API
> L28: - **AI Agent compatible**: Works as a tool in n8n AI Agent workflows (`usableAsTool: true`)
> L54: This is a self-hosted n8n node: n8n Cloud does not run community nodes that n8n has not verified. On n8n 3, set one

## 星数曲线

```mermaid
xychart-beta
    title "samnodehi/n8n-nodes-duckduckgo 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cebdcb4a0710` · [字段定义](../../DATASET.md)*
