# Tencent-Hunyuan/ORAV-Bench

⭐ 14 · Python · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/Tencent-Hunyuan/ORAV-Bench) · [官网](https://orav-bench.github.io) · 组织维护 · 中文 README

**音频-视频生成模型的基准评测流水线工具**

面向全参考音频-视频生成的评测仓库：提供 380 个任务、每任务 2-10 个异构参考（图像/视频/音频，9 种语义角色、30 种角色组合）的基准与成对评判流水线。机制上由 Listener（仅听音频）与 Judge（对照带时间戳的视觉面板）共同产出参考感知的成对判断，支持系统排名、逐点诊断（12 个指标族）、结果复用与断点续评。任务数据与模型生成结果以 ORAV-Bench / ORAV-Bench-Artifacts 单独发布；评测需自行配置评判模型 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 380 任务、9 种语义角色的多模态参考基准
- Listener+Judge 双角色成对评判，声明与人工判断 85.46% 有效一致率
- 12 个诊断指标族（visual/vbench/audiobox 等）按需安装
- orav CLI 提供 prepare/evaluate/rank/diagnostics 四个入口

## 适用场景

- 为音频-视频生成模型提交结果并获得系统排名
- 对比多个模型的生成输出并分析各参考的贡献
- 用独立诊断指标族测量视觉、语音、音乐等维度质量

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L25: This repository provides the **evaluation pipeline**: reference-aware pairwise judging, system ranking, and pointwi
> L46: |`orav evaluate`|Run the Listener and Judge, preserving requests, responses, and comparisons|
> L89: Set the evaluator model names and endpoints in examples/evaluation.json. `judge` and `listener` select entries from

## 星数曲线

```mermaid
xychart-beta
    title "Tencent-Hunyuan/ORAV-Bench 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 13, 14, 14]
```

2026-12-03 10 → 2027-01-02 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `91fa21d2bf1f` · [字段定义](../../DATASET.md)*
