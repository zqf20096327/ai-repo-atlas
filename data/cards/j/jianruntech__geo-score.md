# jianruntech/geo-score

⭐ 37 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/jianruntech/geo-score) · [官网](https://geo-score.dev) · 组织维护 · 中文 README

**检测网站能否被 AI 答案引擎引用的评分与追踪 CLI**

基于公开版本化评分标准的站点可见性测量工具：Level 1 免费无 key 输出 0–100 分（5 支柱、3 道门槛、缺口优先级）；加入自有 API key 后 Level 2/3 可向 OpenAI、Perplexity、Gemini、Anthropic、OpenRouter 提问并按周追踪引用结果，引用数据不计入评分。零依赖，以 CLI、GitHub Action、MCP server 和 9 个 Agent Skills 形式交付，仅测量不代改内容。MIT 许可，前身为 geo-watch。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费无 key 的 0–100 开放评分标准（rubric v1.1，可复算）
- 记录 OpenAI/Anthropic API 返回的引擎内部搜索词（query fan-out）
- 9 个 Agent Skills + MCP server + GitHub Action CI 门禁
- 评分与引用测量分离，引用结果永不计入分数

## 适用场景

- 检查 robots.txt 和 JS 渲染是否挡住了 AI 爬虫
- 按周追踪 ChatGPT/Perplexity 等对买家问题的引用情况
- 找出竞品被引用而自己未被引用的问题
- 在 CI 中设置分数门槛防止部署破坏可抓取性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: **Run geo-score on your site and you get a 0–100 score for whether AI answer engines can reach, read, trust and cite
> L149: |**2 · Ask**|Right now, for a question you care about, do they cite it?|An API key for any of OpenAI, Perplexity, 
> L142: > **Score** (free, no key) → **Ask** one question (your API keys) → **Watch** a question set every week (your API 

## 星数曲线

```mermaid
xychart-beta
    title "jianruntech/geo-score 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-11-23", "2026-12-02", "2026-12-07"]
    y-axis "stars" 31 --> 38
    line [32, 34, 35, 36, 37, 37]
```

2026-11-07 32 → 2026-12-07 37（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `a8c9b65bc5f0` · [字段定义](../../DATASET.md)*
