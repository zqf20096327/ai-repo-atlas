# kyegomez/Open-Neon

⭐ 552 · Python · 推送 2026-12-17 · [GitHub](https://github.com/kyegomez/Open-Neon) · [官网](https://kyegomez.com) · 个人维护

**研究者的 Gemini 4 Neon 风格架构单文件 PyTorch 实现**

以单文件 PyTorch 包形式提供的开源模型架构实现，供研究用途：组合 Sparse Mixture-of-Experts 主干（默认 128 专家、每 token 激活 8 个）与 Gemma 4 风格的混合注意力（局部滑窗与全局注意力按 5:1 交错）、Attention Residuals、多 token 预测草稿器，并可选开启无编码器的多模态通路（原始图像 patch 与音频波形直接投影到解码器嵌入空间）。通过 PyPI 或 GitHub 源码安装，附带端到端示例脚本。README 声明其架构为基于公开资料与推断的合成，非 Google 官方实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 PyTorch 实现，uv pip install 安装
- Sparse MoE 主干（128 专家、8 激活）+ Switch 式负载均衡辅助损失
- Gemma 4 风格混合注意力（p-RoPE、QK-Norm、K=V 共享）与 MTP 草稿器
- 可选无编码器多模态（图像/音频原始输入投影）

## 适用场景

- 研究 MoE 与混合注意力架构的实现细节
- 试验多 token 预测推测式解码
- 作为参考实现搭建自己的 Transformer 变体实验

## 场景标签

 · 领域:AI 模型实现/研究

## 证据(README 行号)

> L12: A single-file PyTorch implementation of an open, research-oriented Gemini 4 Neon-inspired architecture, combining a
> L68: - **Sparse Mixture-of-Experts (MoE)** — Top-`k` routed GeGLU experts (default `128` experts, `8` active per token) 

## 星数曲线

```mermaid
xychart-beta
    title "kyegomez/Open-Neon 星数(近 14 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 606
    line [4, 94, 114, 123, 131, 132, 134, 135, 137, 138, 362, 479, 552, 552]
```

2026-12-17 4 → 2027-01-02 552（+548）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `03927e4c19ce` · [字段定义](../../DATASET.md)*
