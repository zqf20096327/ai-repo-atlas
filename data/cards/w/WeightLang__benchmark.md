# WeightLang/benchmark

⭐ 3 · Rust · NOASSERTION · 推送 2026-11-19 · [GitHub](https://github.com/WeightLang/benchmark) · 组织维护 · 中文 README

**评测 AI agent 编写权重初始化算法能力的 benchmark**

该 benchmark 让被评测的 AI agent 读取 WGT 架构描述，编写可重复运行的权重初始化算法，生成初始权重后与 Normal/Xavier/Kaiming 三种随机对照组在相同数据与训练预算下配对比较。任务固定为手写数字识别与字符级语言建模两项，架构（MLP/CNN/ResNet/Transformer）按固定种子无放回抽取，共 24 个 trial，全部在 CPU、F32、统一优化器设置下运行。执行路径基于 Harbor（agent 环境与独立评分容器）加 WeightLang 原生 Rust 推理与训练，也可不经 Harbor 直接用 CLI 评测。README 明确说明当前评分器不能自动证明权重由所交算法生成，得分仅为初步代理指标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定两项小任务+四类架构按种子无放回抽取，候选与随机对照完全配对
- Harbor 负责隔离 agent 环境与评分容器，WeightLang 原生推理与训练
- 也可不经 Harbor 用 weight-init-bench CLI 直接 emit/evaluate/baselines
- 明确声明评分局限：无法自动验证权重确由所交算法生成

## 适用场景

- 评测 AI agent 对模型架构与权重作用的理解能力
- 复现权重初始化算法与随机基线的配对对照实验
- 审查 agent 产出的初始化算法源码与设计说明

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: 这个 benchmark 让 **AI agent 编写模型权重初始化算法**，再将算法产生的初始权重
> L14: 使用 **Harbor + WeightLang 原生 Rust/wgtime** 执行这一流程。Harbor 负责 agent
> L72: - Harbor reward 是训练后测试准确率的平均值，两个任务权重相等。同时报告各任务

## 星数曲线

```mermaid
xychart-beta
    title "WeightLang/benchmark 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a3c92ef2aab1` · [字段定义](../../DATASET.md)*
