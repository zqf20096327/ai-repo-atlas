# Dendro-Inspector/Dendro-Inspector

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Dendro-Inspector/Dendro-Inspector) · [官网](https://dendroinspector.ai/) · 个人维护

**基于照片识别树木/木材的多模态 agent，附评测与不确定性机制**

面向树木学场景的 eval-driven 多模态 agent：从照片识别树木、树皮、叶片、果实与木材，输出六种判定状态（identified/probable/证据不足等）。核心机制为可执行状态图——模型节点提出有界产物（观察、候选、评审），确定性代码校验证据权限、路由重试与仲裁、撰写最终答案；七个模型节点均不决定结论。默认可用录制的 fixture 离线运行，无需 API key；真实推理需在 .env 配置 provider。作者声明其准确性仅在小开发集上测量，28 张分类卡未经独立树木学家复核。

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

- 可执行状态图：模型提议、确定性代码裁决证据与结论
- 六种输出状态与显式弃权，分辨率不强制到种
- 识别结果与表达层分离，语气配置无法改动结论（契约测试保证）
- 支持 --challenge 用户质疑、--attest-part 部件归属声明与 --field-context

## 适用场景

- 通过照片获得带证据链与不确定性说明的树种判断
- 研究多模态 agent 中证据处理、对抗评审与校准不确定性的参考实现
- 在 CI 中离线复跑识别评测，不产生 API 调用成本

## 场景标签

`模型评测` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L13: An eval-driven, evidence-based, multimodal agent for identifying trees, logs, bark, leaves,
> L29: adversarial review, calibrated uncertainty, evaluation and CI in a multimodal agent.
> L24: **What it is:** a tree and wood identification system in research preview. It names a taxon,

## 星数曲线

```mermaid
xychart-beta
    title "Dendro-Inspector/Dendro-Inspector 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-30"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-12-01 20 → 2026-12-30 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aa7701dfd20e` · [字段定义](../../DATASET.md)*
