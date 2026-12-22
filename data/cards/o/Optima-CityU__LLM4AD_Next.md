# Optima-CityU/LLM4AD_Next

⭐ 707 · Python · BSD-3-Clause · 推送 2026-12-21 · [GitHub](https://github.com/Optima-CityU/LLM4AD_Next) · [官网](https://llm4ad-next.cn) · 组织维护 · 中文 README

**让研究者在一条命令内从问题描述得到可运行的演化算法搜索**

以 Python 包与 CLI 形式提供的自动算法设计平台：用户输入自然语言问题描述，内置 AI 顾问（llm4ad chat）访谈需求并自动生成可运行管线（evaluator、算法骨架、配置与调试器），再通过 EoH、MEoH、ReEvo、MCTS-AHD、Diverse Island GA 等搜索方法驱动 LLM 演化代码。支持将任意仓库中的代码块定位为演化目标，提供 AlphaEvolve 数学基准套件（11 个案例）、长期记忆（全局/项目/任务范围）与算法设计技能文件供 coding agent 使用。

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

- llm4ad chat 交互式顾问自动生成完整可运行管线
- 多种已实现搜索方法：EoH/MEoH/ReEvo/MCTS-AHD/DyCA/Diverse Island GA 等
- Evolve-Block Advisor 扫描并推荐仓库中最值得演化的代码块
- 面向 coding agent 的算法设计技能（SKILL.md）与任务包工作流

## 适用场景

- 把一段优化问题描述快速变成可运行的演化算法搜索项目
- 对已有仓库定位适合算法演化的代码块并启动改进
- 在 AlphaEvolve 数学基准上复现或运行数学优化案例
- 让 coding agent 按技能文件自主设计求解算法

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  From problem description to runnable evolutionary algorithm search — in one command.
> L59: * 🧠 **LLM-Powered Design** & 🧬 **Evolutionary Optimization** combined to automatically evolve top-performing code.
> L60: * 💬 **Interactive Configuration (`llm4ad chat`)** — Your conversational AI consultant that generates the entire run

## 星数曲线

```mermaid
xychart-beta
    title "Optima-CityU/LLM4AD_Next 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 705 --> 733
    line [724, 725, 723, 725, 728, 730, 729, 730, 731, 714, 715, 716, 707, 707]
```

2026-11-23 724 → 2026-12-22 707（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7234387cfae6` · [字段定义](../../DATASET.md)*
