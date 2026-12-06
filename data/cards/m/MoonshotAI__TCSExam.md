# MoonshotAI/TCSExam

⭐ 50 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/MoonshotAI/TCSExam) · [官网](https://moonshotai.github.io/TCSExam/) · 组织维护 · 中文 README

**评测模型-代理系统在理论计算机科研任务上的基准**

面向研究人员运行的基准套件：Full 含 100 个任务、Lite 从中抽取 20 个，覆盖 Lean 定理证明、算法求解器工程、构造与开放猜想四类。任务带 canary GUID 以便从训练语料中排除。运行需 Linux x86-64 主机、Python 3.12+、Docker Engine（Compose/Buildx）与模型 API 账号，由 Harbor 0.22.0 驱动代理并收集输出；默认使用 Kimi Code，亦支持 Claude Code、Codex、Grok Build。得分按四类加权合成 TCSExam Index。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100 任务 Full 套件与 20 任务 Lite 套件，四类任务各覆盖
- Online/Offline 两种 Solver 评测协议，经 --solver-protocol 切换
- 基准 canary GUID 支持从训练语料排除本基准材料
- 统一 Index 计分公式并提供 tcsexam score 命令

## 适用场景

- 评测模型-代理在定理证明与算法实现任务上的能力
- 在相同任务集上对比不同代理配置的验证结果
- 将本基准从训练数据中排除以保持评测有效性

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L10: TCSExam evaluates model–agent systems on verifiable theoretical computer science research tasks.
> L11: This repository is for researchers inspecting tasks, running evaluations, and comparing verified results.
> L23: Full contains 100 tasks. Lite selects 20 from Full, with five from each task

## 星数曲线

```mermaid
xychart-beta
    title "MoonshotAI/TCSExam 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-12-04", "2026-12-06"]
    y-axis "stars" 23 --> 52
    line [25, 34, 37, 40, 43, 44, 46, 47, 48, 49, 50, 50]
```

2026-11-08 25 → 2026-12-06 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `685866d9cf9b` · [字段定义](../../DATASET.md)*
