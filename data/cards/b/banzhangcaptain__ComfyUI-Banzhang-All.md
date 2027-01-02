# banzhangcaptain/ComfyUI-Banzhang-All

⭐ 298 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/banzhangcaptain/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**ComfyUI 的 MiniMax H3/MAGI-2 视频生成节点插件包**

面向 ComfyUI 的中文视频生成自定义节点包，围绕 MiniMax H3 与 MAGI-2 模型提供三段式采样工作流、多段无缝续接、Director Studio、AI Producer Hub、音频驱动与多图驱动一键 MV 等功能，另含多角色换脸（SAM3 追踪）、超分（UltraVSR/ReCaVSR）、插帧、LiveVAE 流式加速与显存预算管理。节点通过放入 custom_nodes 目录安装，需重启 ComfyUI；模型权重与 NVIDIA/Topaz 专有引擎不随仓库分发，缺失时相关节点不启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三段式采样工作流，可在 6GB 显存 GPU 上生成高清视频
- 多段无缝续接、音频驱动与多图驱动一键 MV（MAGI-2 Studio）
- SAM3 追踪的多角色换脸、UltraVSR/ReCaVSR 超分与插帧
- Omni Model Loader 单节点加载 UNet/CLIP/视频与音频 VAE，支持 GGUF 路由

## 适用场景

- 在低显存 GPU 上用 ComfyUI 生成高清视频
- 制作多段续接的长视频短剧或音乐 MV
- 给生成视频做换脸、超分与插帧后期处理

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L20: 1. Put this repository into `ComfyUI/custom_nodes/ComfyUI-Banzhang-All`.
> L84: - New: **MAGI-2 Studio** — all-in-one audio/video engine with adaptive GPU/VRAM scheduling, text/image/audio-guided

## 星数曲线

```mermaid
xychart-beta
    title "banzhangcaptain/ComfyUI-Banzhang-All 星数(近 9 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 237 --> 303
    line [242, 275, 283, 284, 287, 289, 295, 298, 298]
```

2026-12-23 242 → 2027-01-02 298（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1233ee92a789` · [字段定义](../../DATASET.md)*
