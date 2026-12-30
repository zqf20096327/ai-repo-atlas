# MieMieeeee/ComfyUI-Mie-Tela

⭐ 314 · Python · 推送 2026-12-29 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**在 ComfyUI 中调用 Tela 生成带音频的 MiniMax H3 视频与图像**

ComfyUI 自定义节点插件，通过官方 Tela 运行时生成带音频的视频、编辑图像、替换片段中的主体，并对已有图像和视频做放大。功能节点覆盖 FL2VA、Ref2VA、RefVSR、ControlNet、视频续接、FaceFix（YOLO/SAM 3 检测）、配音、两阶段 AV Latent 放大与加速 LoRA。插件内置运行时检测与更新入口（Check Runtime/Update Tela），推荐 Tela v0.6.1（cu128 默认，cu134 可选），并给出多语言教程与低显存/内存配置选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点化接入 Tela 运行时，生成带音轨的 MiniMax H3 视频
- Ref2VA V2 支持最多 16 个引导视频与 16 条独立音频参考
- 原生放大与 RefVSR 的两阶段流程，含 Spark Warmup/Prefix Noise 控制
- 内置运行时下载、版本检查与 VRAM 清理、模型驻留管理

## 适用场景

- 在 ComfyUI 工作流中生成带音频的短视频
- 用多参考视频和语音样本驱动角色合成
- 对已有视频做续接、配音、换主体或放大修复

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L17: ## What this plugin implements
> L21: **Recommended runtime for Windows and Linux: Tela v0.6.1** (cu128 by default, cu134 optional). Fresh installs and *

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 66 --> 336
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258, 270, 282, 296, 314]
```

2026-12-10 88 → 2026-12-30 314（+226）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `e5759aa1f32b` · [字段定义](../../DATASET.md)*
