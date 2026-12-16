# Optima-CityU/LLM4AD_Next

⭐ 714 · Python · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/Optima-CityU/LLM4AD_Next) · [官网](https://llm4ad-next.cn) · 组织维护 · 中文 README

**面向科研与开发者的 LLM 驱动自动算法设计平台**

LLM4AD_Next 是一个自动算法设计平台，将自然语言问题描述转化为可运行的进化算法搜索。内置对话式配置流程（llm4ad chat），自动生成评估器、算法骨架与配置；提供 EoH、MEoH、ReEvo、MCTS-AHD 等多种搜索方法编排器，以及供编码 agent 使用的算法设计技能（SKILL.md）。本地安装需 Python 3.12+ 与 uv/pip，也提供在线演示站点与版本化 Docker 部署镜像。部分搜索方法（FunSearch、HillClimb 等）标注为待实现。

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

- llm4ad chat 对话式生成完整可运行的搜索流水线
- 多种 AHD 搜索方法编排器（IslandGA、EoH、ReEvo、MCTS-AHD、DyCA 等）
- 供编码 agent 调用的算法设计技能与任务打包技能
- 提供在线演示站点与版本化 Docker 部署镜像

## 适用场景

- 用自然语言描述优化问题并自动生成进化算法搜索项目
- 在基准数学优化问题上运行算法演化实验
- 让编码 agent 按 SKILL.md 自主设计并评估求解算法
- 通过 Web 界面创建任务并运行算法演化

## 场景标签

`科研工具` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L4:  LLM-driven automated algorithm design with evolutionary optimization
> L55: Our built-in AI-powered consultant will interview you, instantly understand your requirements, and automatically ge
> L59: * 🧠 **LLM-Powered Design** & 🧬 **Evolutionary Optimization** combined to automatically evolve top-performing code.

## 星数曲线

```mermaid
xychart-beta
    title "Optima-CityU/LLM4AD_Next 星数(近 13 点)"
    x-axis ["2026-11-17", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 713 --> 732
    line [720, 721, 722, 724, 725, 723, 725, 728, 730, 729, 730, 731, 714]
```

2026-11-17 720 → 2026-12-16 714（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2fbde19fe20b` · [字段定义](../../DATASET.md)*
