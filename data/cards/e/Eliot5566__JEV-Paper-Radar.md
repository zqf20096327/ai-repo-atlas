# Eliot5566/JEV-Paper-Radar

⭐ 48 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Eliot5566/JEV-Paper-Radar) · [官网](https://eliot5566.github.io/JEV-Paper-Radar/try/) · 个人维护 · 中文 README

**面向科研者：按研究兴趣筛选新论文并生成带理由的排序阅读清单**

用户用自然语言描述研究兴趣，工具读取 arXiv、bioRxiv、PubMed 及 RSS 源的新论文，对每篇按兴趣逐条判分并给出概率与理由，输出每日页面、RSS 及 HTML/CSV/JSON 导出。默认后端为 Jev 决策模型，可切换 Claude 或 Gemini 后端；提供 Claude Skill ZIP、CLI（run/label/calibrate/check/screen 等命令）、Cochrane 式文献筛查模式与 GitHub Actions 定时运行。成本与 token 记录在 data/ 下可审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按兴趣逐条输出校准概率与筛选理由，附完整审计日志
- 支持 Jev、Claude、Gemini 三种判分后端并可校准阈值
- 提供内置停机规则的系统性综述筛查模式
- GitHub Actions 定时运行，无需自建服务器

## 适用场景

- 每天自动获得与自己研究方向匹配的精选论文清单
- 系统性综述的记录初筛以减少人工阅读量
- 通过 RSS/Zotero 订阅订阅制文献雷达

## 场景标签

`科研工具` `推荐系统` · 领域:学习与行业

## 证据(README 行号)

> L7: Write what you care about in plain English. Paper Radar reads every new paper from arXiv, bioRxiv, PubMed or any RSS
> L41: **Checked against real reviewers, not just claimed:** on four Cochrane reviews it had never seen, screening 19,447 
> L82:  - `ANTHROPIC_API_KEY` to judge with Claude instead of Jev (see below). Set `backend = "claude"` in `radar.toml`.

## 星数曲线

```mermaid
xychart-beta
    title "Eliot5566/JEV-Paper-Radar 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 34 --> 49
    line [37, 35, 39, 41, 42, 43, 45, 46, 47, 48, 48]
```

2026-11-01 37 → 2026-12-04 48（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `bfafb58d2af7` · [字段定义](../../DATASET.md)*
