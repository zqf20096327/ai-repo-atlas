# persephone-tools/persephone

⭐ 161 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/persephone-tools/persephone) · 组织维护

**为低资源语言记录者提供自动音素转写工具**

Persephone 是一个自动音素转写工具，面向语言记录场景：与传统语音识别需要大量发音词典和训练数据不同，它针对低资源语言设计，约一小时带转写的语音数据即可训练转写模型。基于 Python/TensorFlow 实现，当前含一个使用双向 LSTM 与 CTC 损失的模型。以命令行方式运行，图形界面与 API 尚在开发中。注意：项目不再活跃维护，开发已转向 Elpis 与其他方向。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 面向少至一小时转写语音的小数据训练场景
- 基于双向 LSTM 与 CTC 损失的转写模型
- Python/TensorFlow 实现，面向可扩展性设计

## 适用场景

- 为低资源语言文档记录训练音素转写模型
- 在标注语音数据稀缺的情况下辅助转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Persephone (/pərˈsɛfəni/) is an automatic phoneme transcription tool.
> L29: Currently just one model is implemented, which uses bidirectional long

## 星数曲线

```mermaid
xychart-beta
    title "persephone-tools/persephone 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-20", "2026-12-26"]
    y-axis "stars" 159 --> 162
    line [160, 161, 161]
```

2026-12-14 160 → 2026-12-26 161（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `28b7c8f65864` · [字段定义](../../DATASET.md)*
