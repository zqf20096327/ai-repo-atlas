# mlnjsh/ai-research-radar

⭐ 14 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mlnjsh/ai-research-radar) · 个人维护

**自更新的 AI 论文追踪雷达：自动抓取并摘要 arXiv 新论文**

基于 GitHub Actions 的 arXiv 论文追踪项目：每 6 小时自动抓取 cs.AI/cs.LG/cs.CL/cs.CV 等类目的新论文，自动摘要并按机器学习、LLM 与 Agent、计算机视觉、RAG 等主题分类写入 README，同时生成 24 小时趋势话题与每周一发布的周报。面向希望跟进 AI 研究动态的用户；可通过 fork 仓库、配置 Secrets（可选 AI 摘要）与编辑 config.py 自定义追踪类目、关键词和更新频率。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Actions 每 6 小时自动抓取、摘要并分类 arXiv 新论文
- 生成 24 小时趋势话题与每周一自动生成的 Weekly Digest
- 支持自定义 arXiv 类目、优先关键词、每类论文数与更新频率
- 可选配置 OPENAI_API_KEY 启用 AI 摘要

## 适用场景

- 每天了解 arXiv 上新发布的 AI 论文
- 按自定义关键词追踪自己研究方向的论文
- 每周查看 AI 研究趋势汇总

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: ### *Self-Updating AI Paper Tracker — Powered by GitHub Actions*
> L12: No manual curation needed. GitHub Actions fetches, summarizes, and categorizes new papers automatically.
> L25: ## 📰 Today's Papers

## 星数曲线

```mermaid
xychart-beta
    title "mlnjsh/ai-research-radar 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4219933c704b` · [字段定义](../../DATASET.md)*
