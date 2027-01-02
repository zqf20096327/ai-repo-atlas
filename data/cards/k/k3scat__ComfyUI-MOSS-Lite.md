# k3scat/ComfyUI-MOSS-Lite

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/k3scat/ComfyUI-MOSS-Lite) · [官网](https://huggingface.co/k3scat/MOSS-Image-Lite-Encoder-2B-4B) · 个人维护 · 中文 README

**ComfyUI 插件：用 2B/4B 编码器运行 MOSS-Image 以降显存**

非官方 ComfyUI 自定义节点，用自训练的 2B 或 4B 文本编码器替换 MOSS-Image 原装 9B 编码器，图像质量接近原版；仅替换文本编码器，MOSS-Image 主模型不变。作者在 1,007 条 prompt（44% 中文）上用 Qwen3-VL-4B 问答与短语回读做了对比评测，报告显存峰值与实测速度（RTX 3080 10GB 上后续每图约 2.5 秒）。安装方式为克隆仓库到 custom_nodes，无需额外依赖。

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

- 2B 编码器峰值显存约 7.8 GB，可在 10 GB 显卡运行
- 附 1,007 prompt 的对比评测与显存/速度实测数据
- 通过替换 Load CLIP 节点接入既有 ComfyUI 工作流
- 支持搭配 4-step LoRA（CFG 1 + ManualSigmas）

## 适用场景

- 在 10GB 级显存的显卡上运行 MOSS-Image 文生图
- 为现有 ComfyUI 工作流替换更小的文本编码器
- 生成含动漫/游戏角色或中英文文字的图像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Run MOSS-Image with a 2B or 4B text encoder instead of the original 9B, at nearly the same image quality.
> L7: This replaces only the text encoder. You still need the MOSS-Image model, which is unchanged. Unofficial project, no

## 星数曲线

```mermaid
xychart-beta
    title "k3scat/ComfyUI-MOSS-Lite 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 7, 7]
```

2026-12-30 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9eebf4b22a20` · [字段定义](../../DATASET.md)*
