# Dendro-Inspector/Dendro-Inspector

⭐ 21 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Dendro-Inspector/Dendro-Inspector) · [官网](https://dendroinspector.ai/) · 个人维护

**从照片识别树木/木材的多模态评估驱动 agent**

以可执行状态机（图）为核心的多模态树木与木材鉴定系统，研究预览阶段：照片先转为类型化观察，候选分类单元须通过参考卡片验证、对抗性复审，由确定性代码而非模型作出最终裁决，输出六种结果状态之一。定位同时是证据处理、校准不确定性与评估/CI 的参考实现。仅在小开发集上测过准确率，28 张分类卡未经独立树木学家复核，明确声明不替代专业鉴定、不用于安全/食用判断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六种结构化结果状态（identified/probable/insufficient_evidence 等），不强制到种级
- 确定性代码拥有最终裁决权，七处模型调用仅产出观察/候选/复审
- 区分已确认名（validated_identity）与未确认假设（visual_hypothesis）
- --fake 回放机制使全部测试与 CI 无需凭证、网络与费用

## 适用场景

- 根据树皮/叶片/果实照片获取带证据链与置信度的鉴定结论
- 作为多模态 agent 证据处理与评估的参考实现来学习
- 复检先前的鉴定结果并提交自己观察到的现场证据

## 场景标签

`多模态` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L13: An eval-driven, evidence-based, multimodal agent for identifying trees, logs, bark, leaves,
> L24: **What it is:** a tree and wood identification system in research preview. It names a taxon,
> L44: Dendro Inspector is a typed state machine. Model nodes propose bounded artifacts;

## 星数曲线

```mermaid
xychart-beta
    title "Dendro-Inspector/Dendro-Inspector 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-20"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-21 20 → 2026-12-20 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `301d26eb8d42` · [字段定义](../../DATASET.md)*
