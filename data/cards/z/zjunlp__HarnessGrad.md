# zjunlp/HarnessGrad

⭐ 31 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zjunlp/HarnessGrad) · [官网](https://zjunlp.github.io/HarnessGrad/) · 组织维护 · 中文 README

**运行并对比 harness 自我改进方法的实验平台**

用于运行与比较 agent harness 自我改进（RSI）方法的平台：以 harness × method × benchmark 三轴组织实验，提供任务执行与评分、执行隔离、候选 harness 版本管理，并记录每轮学习曲线与变更依据。内置 11 个 harness、9 种 RSI 方法与 49 个 benchmark 适配器；支持自带 harness/方法/benchmark，以及按领域定制 harness 并利用会话反馈在测试时演进。需 Linux 或 WSL 2、Git、uv、bubblewrap 与 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- harness × method × benchmark 三轴实验组织，记录每轮曲线与变更依据
- 内置 11 个 harness、9 种 RSI 方法、49 个 benchmark 声明适配器
- 支持自带 harness/方法/benchmark 的接入方式
- Console 工作台检查实验、harness 版本与任务轨迹，支持本地定制与测试时演进

## 适用场景

- 在同一记录条件下对比不同 harness 自我改进方法的效果
- 为特定领域构建并依据使用反馈持续改进 agent harness
- 研究 harness 随轮次演化对 benchmark 表现的影响

## 场景标签

`模型评测` `Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Run experiments and customize agent harnesses. Compare harness changes on benchmarks. Build a harness for your doma
> L90: A research run is one point in a **harness × method × benchmark** space: a *harness* solves tasks, a *method* propo

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/HarnessGrad 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-10", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-11-25 27 → 2026-12-24 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c2626012e886` · [字段定义](../../DATASET.md)*
