# lucidrains/transfusion-pytorch

⭐ 1,414 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/lucidrains/transfusion-pytorch) · 个人维护

**Transfusion 多模态模型（下一词预测+图像扩散）的 PyTorch 复现**

对 MetaAI 论文 Transfusion 的 PyTorch 实现：单一多模态模型同时做文本的下一 token 预测与图像生成，本仓库将扩散替换为 flow matching，并尝试扩展到任意数量模态。提供单模态/多模态、图像编解码、批量交错文本+模态采样（sample_many，共享 kv-cache 前向与 odeint 轨迹）、生成起始强制模态、多离散模态注册等用法。以 pip 包发布，示例训练脚本需安装 examples 依赖。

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

- 单一模型同时支持文本下一 token 预测与图像生成（flow matching 替代扩散）
- sample_many 并行批量采样交错文本+模态样本，共享 kv-cache 与 odeint 轨迹
- 支持注册任意混合的离散/连续模态，各模态可带 encoder/decoder
- 可指定生成起始模态及形状

## 适用场景

- 训练自己的文本+图像多模态生成模型
- 研究/复现 Transfusion 与 flow matching 组合
- 实验注册自定义离散或连续模态

## 场景标签

`图像生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5: Pytorch implementation of Transfusion, "Predict the Next Token and Diffuse Images with One Multi-Modal Model", from 
> L7: In this repo, we will substitute diffusion with flow matching given the success of Flux from Black Forest Labs (but 

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/transfusion-pytorch 星数(近 6 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-21", "2026-12-06", "2026-12-12", "2026-12-14"]
    y-axis "stars" 1411 --> 1415
    line [1413, 1414, 1412, 1413, 1414, 1414]
```

2026-11-15 1,413 → 2026-12-14 1,414（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3a4a308a06ff` · [字段定义](../../DATASET.md)*
