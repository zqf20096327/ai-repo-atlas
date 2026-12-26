# Dendro-Inspector/Dendro-Inspector

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Dendro-Inspector/Dendro-Inspector) · [官网](https://dendroinspector.ai/) · 个人维护

**从照片识别树木/木材的 eval 驱动多模态 agent**

基于可执行状态机图的多模态识别 agent：输入照片后经输入守卫、类型化观察、候选卡验证、对抗性审查与有界决策六个确定性环节产出结论，模型节点只提案产物，代码决定可采信性与最终判定。输出六种状态（identified/probable/insufficient_evidence 等）与分辨率（family 至 species），证据不足时明确弃权并请求补充照片。带 28 张分类群参考卡、评测与 CI 固件回放路径，无需 API key 即可运行示例；处于 research preview，准确率仅在小型开发集上测量，明确不可用于安全/木材真伪/食用性判断。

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

- 可执行图架构：模型提案、确定性代码验证与决策
- 六种结构化结果状态，含显式弃权与知识覆盖缺口判定
- 28 张分类群参考卡驱动候选验证与证据权威投影
- fixture 回放的 fake 模式：测试与 CI 无需凭据与网络

## 适用场景

- 从树木/树皮/叶片/木材照片获取有证据支撑的物种假说
- 研究多模态 agent 中的证据处理与校准不确定性实现
- 在无 API key 环境下回放评测场景验证 agent 行为

## 场景标签

`模型评测` `多模态` `目标检测` · 领域:评测与运维

## 证据(README 行号)

> L13: An eval-driven, evidence-based, multimodal agent for identifying trees, logs, bark, leaves,
> L24: **What it is:** a tree and wood identification system in research preview. It names a taxon,
> L29: adversarial review, calibrated uncertainty, evaluation and CI in a multimodal agent.

## 星数曲线

```mermaid
xychart-beta
    title "Dendro-Inspector/Dendro-Inspector 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `26ba55bfdc6c` · [字段定义](../../DATASET.md)*
