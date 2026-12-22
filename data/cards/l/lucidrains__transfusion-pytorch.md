# lucidrains/transfusion-pytorch

⭐ 1,414 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/transfusion-pytorch) · 个人维护

**MetaAI Transfusion 多模态模型的 PyTorch 复现实现**

对 MetaAI 论文《Predict the Next Token and Diffuse Images with One Multi-Modal Model》的 PyTorch 实现，将原论文中的扩散替换为 flow matching，并尝试扩展到任意数量模态。支持语言与连续/离散模态混合注册、图像自动编解码、classifier free guidance、批量交错采样的 sample_many（共享 kv cache 前向与联合 odeint 轨迹）、生成起始模态强制与基于 prefill 的 in-context 示例条件采样，附带多个示例训练脚本。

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

- 单模型同时预测文本 token 与生成图像（flow matching 替代扩散）
- 支持注册任意数量的离散与连续模态，各自可选 encoder/decoder
- sample_many 批量交错采样，共享 kv cache 前向与联合 odeint 轨迹
- force_modality_at_start 强制生成起始模态及形状；model.prefill 复用演示视频 KV cache

## 适用场景

- 复现或实验 Transfusion 式文本+图像统一多模态训练
- 搭建自定义多模态（文本/音频/图像/视频/动作序列）生成模型
- 训练机器人 in-context dexterity 类的动作生成示例

## 场景标签

`多模态` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Pytorch implementation of Transfusion, "Predict the Next Token and Diffuse Images with One Multi-Modal Model", from 
> L7: In this repo, we will substitute diffusion with flow matching given the success of Flux from Black Forest Labs (but 
> L139: In addition to language (the default causal discrete stream), you can register any mix of causal discrete (`num_to

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/transfusion-pytorch 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-12", "2026-12-22"]
    y-axis "stars" 1411 --> 1415
    line [1412, 1413, 1414, 1414]
```

2026-11-23 1,412 → 2026-12-22 1,414（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fb65b76d09ed` · [字段定义](../../DATASET.md)*
