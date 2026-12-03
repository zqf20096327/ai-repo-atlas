# Optima-CityU/LLM4AD_Next

⭐ 728 · Python · BSD-3-Clause · 推送 2026-11-30 · [GitHub](https://github.com/Optima-CityU/LLM4AD_Next) · [官网](https://llm4ad-next.cn) · 组织维护 · 中文 README

**面向研究者的 LLM 驱动自动算法设计平台**

以 LLM 结合进化优化自动设计算法的开源平台：用户提供问题描述，平台通过交互式对话（llm4ad chat）生成可运行的评估器、算法骨架、配置与调试器，并支持 EoH、ReEvo、IslandGA、MCTS-AHD 等多种搜索方法编排。提供 CLI、Python API、Web UI 与在线演示；含 AlphaEvolve 数学基准测试套件（11 个案例）、Evolve-Block 代码块推荐、MindMemOS 记忆系统及面向编码 agent 的算法设计技能（SKILL.md）。本地安装需 Python 3.12+ 与 uv/pip。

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

- 交互式 llm4ad chat 从自然语言问题生成可运行的进化搜索项目
- 多种 AHD 搜索方法（EoH/ReEvo/IslandGA/MEoH/MCTS-AHD/DyCA 等）可配置切换
- 面向编码 agent 的 SKILL.md 算法设计技能与任务打包流程
- 提供在线演示、Docker Hub 部署镜像与长期记忆功能

## 适用场景

- 将优化问题描述转为可运行的进化算法搜索项目
- 在数学基准问题上运行 LLM 驱动的算法演化实验
- 让编码 agent 读取技能文件自主设计求解器
- 扫描现有仓库推荐可演化的代码块

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4:  LLM-driven automated algorithm design with evolutionary optimization
> L55: Our built-in AI-powered consultant will interview you, instantly understand your requirements, and automatically ge
> L59: * 🧠 **LLM-Powered Design** & 🧬 **Evolutionary Optimization** combined to automatically evolve top-performing code.

## 星数曲线

```mermaid
xychart-beta
    title "Optima-CityU/LLM4AD_Next 星数(近 16 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03"]
    y-axis "stars" 672 --> 733
    line [687, 689, 691, 677, 714, 717, 718, 719, 720, 721, 722, 724, 725, 723, 725, 728]
```

2026-10-31 687 → 2026-12-03 728（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `681726becb66` · [字段定义](../../DATASET.md)*
