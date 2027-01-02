# lucidrains/transfusion-pytorch

⭐ 1,415 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/lucidrains/transfusion-pytorch) · 个人维护

**研究者：复现 MetaAI Transfusion 多模态模型的 Pytorch 实现**

MetaAI 论文 Transfusion 的 Pytorch 实现：单一 Transformer 内同时做文本下一 token 预测与图像扩散，本仓库以 flow matching 替代 diffusion，并尝试扩展到任意数量模态。提供 Transfusion 类及 Modality/ModalitySample/ModalityBatch 等接口，支持注册离散或连续流模态、自定义 FieldCodec（文本/图像/音频/结构化字段）、批量交错采样（kv cache 与共享 odeint 轨迹）、强制起始模态、KV 预填充等，附多个训练示例脚本与引文列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单模型同时预测下一 token 与生成图像，扩散部分以 flow matching 替代
- 支持注册任意数量离散/连续模态及自定义 FieldCodec
- sample_many 并行批量解码交错文本+模态样本（kv cache、共享 odeint）
- 提供多模态 MNIST、TTS+STT、In-Context Dexterity 等训练示例

## 适用场景

- 训练自己的文本+图像统一多模态模型
- 实验文本/音频/图像以外的自定义模态生成
- 复现 Transfusion 论文结果并做架构研究

## 场景标签

`多模态` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L5: Pytorch implementation of Transfusion, "Predict the Next Token and Diffuse Images with One Multi-Modal Model", from 
> L7: In this repo, we will substitute diffusion with flow matching given the success of Flux from Black Forest Labs (but 
> L200: In addition to language (the default causal discrete stream), you can register any mix of causal discrete (`num_to

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/transfusion-pytorch 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1411 --> 1416
    line [1412, 1413, 1414, 1415, 1415]
```

2026-12-04 1,412 → 2027-01-02 1,415（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b8268ea58c9f` · [字段定义](../../DATASET.md)*
