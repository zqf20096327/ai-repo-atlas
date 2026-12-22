# zjunlp/HarnessGrad

⭐ 31 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zjunlp/HarnessGrad) · [官网](https://zjunlp.github.io/HarnessGrad/) · 组织维护 · 中文 README

**运行并对比 harness 自我改进方法的实验平台**

面向 agent harness 研究的实验平台：以 harness × method × benchmark 三轴组织实验，提供任务运行与评分、隔离执行、候选 harness 版本控制，并按轮次记录学习曲线与运行凭据。内置 11 个 harness、9 种 RSI 方法与 49 个 benchmark 适配器，支持自带 harness/方法/benchmark 接入。另提供领域定制工作流：从任务示例出发提出插件修改、在验证任务上逐一比较候选并冻结交付版本；安装要求 Linux 或 WSL 2、Git、uv 与 bubblewrap。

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

- harness × method × benchmark 空间的实验组织与同条件对比记录
- 内置 11 个 harness、9 种 RSI 方法、49 个 benchmark 声明适配器
- 候选 harness 的隔离执行与版本控制（记录 hash 与变更）
- 领域定制工作流与基于会话反馈的 test-time evolving

## 适用场景

- 比较不同自我改进方法在 benchmark 上对 harness 的改进曲线
- 为自己的领域构建并从使用反馈中迭代 agent harness
- 在统一记录条件下复现与审查 harness 实验结果

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3:  Run experiments and customize agent harnesses. Compare harness changes on benchmarks. Build a harness for your doma
> L88: A research run is one point in a **harness × method × benchmark** space: a *harness* solves tasks, a *method* propo
> L121: ### 📦 Installation

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/HarnessGrad 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31]
```

2026-11-23 27 → 2026-12-22 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `64b704fd4a5d` · [字段定义](../../DATASET.md)*
