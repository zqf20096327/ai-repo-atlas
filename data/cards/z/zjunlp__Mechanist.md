# zjunlp/Mechanist

⭐ 86 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zjunlp/Mechanist) · [官网](http://mechanist.openkg.cn/) · 组织维护 · 中文 README

**研究 LLM 内部机制的 Claude Code 插件**

Mechanist 是面向大模型机制可解释性研究的 Claude Code 插件，把 32 类机制研究方法、11 份研究者经验笔记、约 1.4 万篇可解释性论文与 1.57 亿节点的引文网络打包为 agent 可调用的资源，输出带可追溯证据链的科学发现。提供两种模式：Light Mode 不预设流程、由基础模型自行规划研究；Research Mode 按 Claim→Experiment→Verify→Iteration 四阶段编排子 agent，全程以 CLAIMS_LEDGER.md 记录每条主张的验证过程。安装需在 Claude Code 内执行插件命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个机制研究方法（11 个方法族）附原论文与代码模板
- 约 14,000 篇可解释性论文与 1.57 亿节点跨学科引文网络
- Research Mode 四阶段流水线，Claim Ledger 跟踪每条主张到最终结论
- Light Mode 不预设流程，由基础模型自行规划并调用资源

## 适用场景

- 用自然语言提交神经网络内部机制的研究问题并自动开展实验
- 检索可解释性论文或梳理某研究方向的发展脉络
- 复现可解释性相关论文并得到逐条主张的验证报告

## 场景标签

`编码 Agent` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L35: **Mechanist** is a Claude Code plugin for studying the internal mechanisms of large models. It gives agents direct 
> L48: Mechanist supports two modes. You can let the agent plan its own research (**Light Mode**) or have it follow a pred
> L90: 2. **Experiment** — Routes to the appropriate mechanistic method, generates experiment code, runs sanity checks, de

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/Mechanist 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-18", "2026-12-23", "2026-12-26", "2026-12-30"]
    y-axis "stars" 81 --> 87
    line [82, 83, 84, 85, 86, 86]
```

2026-12-01 82 → 2026-12-30 86（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bd1119df38e5` · [字段定义](../../DATASET.md)*
