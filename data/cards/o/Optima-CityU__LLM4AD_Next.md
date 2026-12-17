# Optima-CityU/LLM4AD_Next

⭐ 715 · Python · BSD-3-Clause · 推送 2026-12-17 · [GitHub](https://github.com/Optima-CityU/LLM4AD_Next) · [官网](https://llm4ad-next.cn) · 组织维护 · 中文 README

**让研究者用一条命令从问题描述生成可运行的进化算法搜索**

基于 LLM 与进化优化的自动算法设计平台：用户提供自然语言问题描述，平台通过交互式对话生成可运行的评估器、算法骨架、配置与调试器，并支持 EoH、ReEvo、IslandGA、MCTS-AHD 等多种搜索方法编排器。提供在线演示、Web UI、Python 包与 CLI（llm4ad chat/run）、Evolve-Block 代码块推荐、长期记忆模块及 AlphaEvolve 数学基准套件。本地运行需 Python 3.12+，通过 uv 或 pip 安装，另有 Docker 部署镜像。面向算法设计与优化研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 交互式 llm4ad chat 从自然语言问题生成完整可运行搜索项目
- 提供 EoH、MEoH、ReEvo、MCTS-AHD 等已实现的 AHD 搜索方法编排器
- 面向 coding agent 的算法设计技能（SKILL.md）与任务包打包流程
- 附带 AlphaEvolve 数学基准套件与在线演示站点

## 适用场景

- 为组合优化问题（如 TSP）自动演化启发式算法
- 在研究工作流中对代码关键块进行进化改进
- 复现或扩展 AlphaEvolve 数学优化基准实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4:  LLM-driven automated algorithm design with evolutionary optimization
> L55: Our built-in AI-powered consultant will interview you, instantly understand your requirements, and automatically ge
> L194: Requires **Python 3.12+** (pinned in `.python-version`) and uv (recommended) or pip. A plain `uv sync` sets up eve

## 星数曲线

```mermaid
xychart-beta
    title "Optima-CityU/LLM4AD_Next 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 713 --> 732
    line [720, 721, 722, 724, 725, 723, 725, 728, 730, 729, 730, 731, 714, 714]
```

2026-11-18 720 → 2026-12-17 714（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3d573cb0fb2a` · [字段定义](../../DATASET.md)*
