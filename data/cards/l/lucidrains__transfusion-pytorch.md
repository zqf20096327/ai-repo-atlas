# lucidrains/transfusion-pytorch

⭐ 1,414 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lucidrains/transfusion-pytorch) · 个人维护

**研究者用的 Transfusion 多模态模型 PyTorch 实现**

MetaAI 论文《Predict the Next Token and Diffuse Images with One Multi-Modal Model》的 PyTorch 实现。以 flow matching 替代原论文中的扩散（作者注明受 Flux 影响），并尝试扩展到任意数量模态：支持语言（causal 离散流）与任意混合的离散/连续流模态注册，各模态可配 encoder/decoder。提供 classifier free guidance、KV cache 批量并行采样（sample_many）、生成时强制起始模态、预填充演示视频复用 KV cache 等机制，并附带多个可运行训练示例（多模态 MNIST、TTS+STT、MuJoCo 操作等）。面向研究复现与实验。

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

- 单一 Transformer 同时做下一 token 预测与流匹配图像生成
- 可注册任意数量离散/连续模态，各模态独立 encoder/decoder
- sample_many 批量并行解码：文本共享 kv-cache 前向、模态共享 odeint 轨迹
- In-Context Dexterity：prefill 演示视频后按实时帧采样动作块

## 适用场景

- 复现或实验文本+图像多模态联合生成
- 扩展 Transfusion 到音频、视频、动作等自定义模态
- 跑通 MNIST、TTS+STT 等小型多模态训练示例

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5: Pytorch implementation of Transfusion, "Predict the Next Token and Diffuse Images with One Multi-Modal Model", from 
> L7: In this repo, we will substitute diffusion with flow matching given the success of Flux from Black Forest Labs (but 
> L147: In addition to language (the default causal discrete stream), you can register any mix of causal discrete (`num_to

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/transfusion-pytorch 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-12", "2026-12-26"]
    y-axis "stars" 1411 --> 1415
    line [1412, 1413, 1414, 1414]
```

2026-11-27 1,412 → 2026-12-26 1,414（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9f2cc6905a7c` · [字段定义](../../DATASET.md)*
