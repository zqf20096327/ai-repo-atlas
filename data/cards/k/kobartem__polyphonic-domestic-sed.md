# kobartem/polyphonic-domestic-sed

⭐ 3 · Python · 推送 2026-12-07 · [GitHub](https://github.com/kobartem/polyphonic-domestic-sed) · 个人维护

**智能家居家用声事件的复音检测研究流水线与方法展示**

一个面向智能家居声学监测的复音声事件检测（SED）研究项目的方法论展示仓库：对 15 类家庭声音进行检测并定位 onset/offset 时间边界。流程涵盖多环境音频采集、Label Studio 多人标注与 IoU 一致性审计、防泄漏的按采集者分组切分、基于 Binary Relevance 的 Random Forest 与 MLP 段级多标签分类、逐类阈值校准，以及滑窗推理加 3 秒时序中值滤波的连续 SED 后处理。仓库不含音频、特征、模型权重与标注数据，仅供方法参考与技术审阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 类家庭声音的复音检测与 onset/offset 时间定位
- Binary Relevance 多标签分类（Random Forest 与 MLP）加逐类阈值校准
- 采集者分组 Monte Carlo 切分避免麦克风与房间声学泄漏
- 滑窗推理配合时序中值滤波与 Segment-based Macro F1 评估

## 适用场景

- 参考家用声事件检测的完整建模范式与评估方法
- 学习复音 SED 的滑窗推理与中值滤波后处理实现
- 研究多人标注一致性审计与防泄漏数据切分策略

## 场景标签

 · 领域:音频/声学信号处理

## 证据(README 行号)

> L12: This project addresses **polyphonic Sound Event Detection (SED)** for smart-home acoustic monitoring: identifying w
> L19: 4. **Segment-Level Multi-Label Classification:** Leakage-free collector-grouped dataset splitting, acoustic feature

## 星数曲线

```mermaid
xychart-beta
    title "kobartem/polyphonic-domestic-sed 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `54d1c0f3a401` · [字段定义](../../DATASET.md)*
