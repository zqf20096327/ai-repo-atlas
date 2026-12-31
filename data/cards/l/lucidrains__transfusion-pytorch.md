# lucidrains/transfusion-pytorch

⭐ 1,415 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lucidrains/transfusion-pytorch) · 个人维护

**研究者用的 Transfusion 多模态论文 PyTorch 实现**

MetaAI 论文 Transfusion 的 PyTorch 实现，用单一 Transformer 同时做下一 token 预测与图像扩散；本仓库以 flow matching 替代扩散，并尝试扩展到任意数量模态。提供 pip 安装的库，支持文本/图像/音频/结构化字段的编解码器（TextCodec/ImageCodec/AudioCodec 等）、批量交错采样（sample_many，共享 kv cache 与 odeint 轨迹）、生成时强制起始模态、以及训练示例脚本（多模态 MNIST、TTS+STT、MuJoCo 操作）。面向研究与实验用途，含多层中间状态返回等研究接口。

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

- 单模型同时预测文本 token 与生成连续模态（flow matching）
- 支持任意数量模态注册，含文本/图像/音频/结构化编解码器
- sample_many 批量并行采样：共享 kv cache 前向与 odeint 轨迹
- 提供多模态 MNIST、TTS+STT、In-Context Dexterity 等训练示例

## 适用场景

- 复现或实验 Transfusion 式多模态预训练
- 训练单一模型同时完成 TTS 与 STT
- 在自定义模态（如 FASTA 蛋白质序列）上做多模态训练
- 研究 block causal 注意力下的生成中间状态

## 场景标签

`多模态` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L5: Pytorch implementation of Transfusion, "Predict the Next Token and Diffuse Images with One Multi-Modal Model", from 
> L7: In this repo, we will substitute diffusion with flow matching given the success of Flux from Black Forest Labs (but 

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/transfusion-pytorch 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-12", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1411 --> 1416
    line [1412, 1413, 1414, 1415, 1415]
```

2026-12-02 1,412 → 2026-12-31 1,415（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `aace55c4e95a` · [字段定义](../../DATASET.md)*
