# Eliot5566/paper-radar

⭐ 50 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Eliot5566/paper-radar) · [官网](https://eliot5566.github.io/JEV-Paper-Radar/try/) · 个人维护 · 中文 README

**给研究者把 arXiv 论文流筛成带理由和来源的排序阅读清单**

面向论文筛选的命令行与 GitHub Actions 工作流：读取 arXiv、bioRxiv、PubMed 及任意 RSS，对每条新论文按用户用自然语言写的兴趣逐条提问，由决策模型返回概率并给出理由与来源，输出 HTML/CSV/JSON/RSS 每日页面，支持 `calibrate` 在自有标注上拟合阈值。可通过 MCP 服务器或 Claude 插件被 Codex、Claude Code 调用，另有可上传的 Skill ZIP；也提供系统综述筛选模式与 Cochrane 基准。需要 fork 仓库与一个模型 API key（Jev/Claude/Gemini/OpenRouter），`demo` 子命令可离线展示页面。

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

- 每兴趣一条是/否问题取回概率，而非生成式摘要，单日全量 arXiv 成本约 $0.06
- 支持 Jev、Claude、Gemini Decision 1、OpenRouter 多后端判分，阈值可自行校准
- MCP 服务器与 Claude 插件接入 Codex/Claude Code，Skill ZIP 无需单独模型 key
- 系统综述筛选模式：内置停止规则按排序顺序阅读

## 适用场景

- 每天自动筛出自己研究方向的必读论文并订阅 RSS
- 为读书会从几篇候选链接中挑选汇报论文
- 系统综述中预筛大量记录并节省阅读量

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **About 1,500 new papers reach arXiv every weekday. Paper Radar tells you which few to read, and why.**
> L43: The daily workflow described below uses numeric judgement rather than generated summaries. It asks a model one yes/
> L57: **Checked against real reviewers, not just claimed:** on four Cochrane reviews it had never seen, screening 19,447 

## 星数曲线

```mermaid
xychart-beta
    title "Eliot5566/paper-radar 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 48 --> 51
    line [49, 50, 50]
```

2026-12-18 49 → 2026-12-23 50（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `675ce88f6db8` · [字段定义](../../DATASET.md)*
