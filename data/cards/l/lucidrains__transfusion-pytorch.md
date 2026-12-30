# lucidrains/transfusion-pytorch

⭐ 1,415 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lucidrains/transfusion-pytorch) · 个人维护

**面向研究者的 Transfusion 多模态模型 PyTorch 实现**

MetaAI 论文 Transfusion（同一多模态模型中同时预测下一 token 与扩散图像）的 PyTorch 实现。作者将扩散替换为 flow matching，并尝试扩展到任意数量模态：支持注册多个离散或连续模态（各自可选 encoder/decoder）、文本与模态交错采样、生成起始强制指定模态、prefill 演示视频到 KV cache 后按帧采样动作块。提供 pip 安装与文本/音频/图像 MNIST、TTS+STT、MuJoCo 等训练示例脚本。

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

- 单模型同时处理文本 token 预测与 flow matching 图像生成
- 支持注册任意数量的离散/连续模态，各带可选 encoder/decoder
- sample_many 并行批量采样交错文本+模态样本，共享 kv-cache 前向
- 提供 forward 返回逐层中间状态的 research 接口

## 适用场景

- 复现或实验 Transfusion 式多模态预训练
- 训练跨文本、音频、图像的统一模型（如多模态 MNIST、TTS+STT 示例）
- 基于视频演示做上下文模仿的机器人动作块生成

## 场景标签

`多模态` `模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Pytorch implementation of Transfusion, "Predict the Next Token and Diffuse Images with One Multi-Modal Model", from 
> L7: In this repo, we will substitute diffusion with flow matching given the success of Flux from Black Forest Labs (but 
> L147: In addition to language (the default causal discrete stream), you can register any mix of causal discrete (`num_to

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/transfusion-pytorch 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-06", "2026-12-12", "2026-12-30"]
    y-axis "stars" 1411 --> 1416
    line [1412, 1413, 1414, 1415]
```

2026-12-01 1,412 → 2026-12-30 1,415（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b3d69b628d87` · [字段定义](../../DATASET.md)*
