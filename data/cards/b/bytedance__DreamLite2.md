# bytedance/DreamLite2

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/bytedance/DreamLite2) · [官网](https://arxiv.org/abs/2612.12225) · 组织维护

**0.39B 端侧文生图与指令编辑模型，移动端秒级生成**

字节跳动发布的论文官方实现：一个 0.39B 的混合注意力 Diffusion Transformer，统一支持文本生成图像、单图/多图指令编辑与手绘标注交互式编辑，面向移动设备部署。通过轻量潜空间压缩与两阶段步数蒸馏实现 4 步推理，在 iPhone 17 Pro 上 1024×1024 生成低于 3 秒。提供 base（20 步 CFG）与 mobile（4 步无 CFG）两个权重，基于 transformers 的 Python pipeline 与 Gradio 网页界面；代码 Apache 2.0，权重 CC BY-NC 4.0（非商用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0.39B 混合 DiT 架构，前两/末两块全注意力、中间 16 块线性注意力
- 4 步推理，iPhone 17 Pro 上 1024×1024 生成 1.926 秒
- 支持指令编辑、多图合成（最多 4 输入）与手绘标注交互式编辑
- 提供 DreamLite2-base 与 DreamLite2-mobile 两个检查点

## 适用场景

- 在手机上离线运行文生图与图像编辑
- 通过自然语言指令或手绘标注修改图片内容
- 将最多四张图片合成为一张
- 研究者复现论文基准评测

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L25: We introduce **DreamLite2**, a compact Diffusion Transformer (**0.39B**) that unifies text-to-image generation with
> L27: DreamLite2 combines hybrid attention with lightweight latent compression to reduce computational costs. Through two
> L48: DreamLite2 requires `transformers>=5.16.1` for Qwen3.5 support.

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/DreamLite2 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2027-01-01 39 → 2027-01-02 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0c95080a4d46` · [字段定义](../../DATASET.md)*
