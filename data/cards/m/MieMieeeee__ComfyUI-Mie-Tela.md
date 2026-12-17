# MieMieeeee/ComfyUI-Mie-Tela

⭐ 158 · Python · 推送 2026-12-16 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 插件：用 Tela 运行时生成带音频的 MiniMax H3 视频**

面向 ComfyUI 用户的自定义节点集，通过官方 Tela 运行时在 ComfyUI 内生成带音频的 MiniMax H3 视频。提供 FL2VA 文生视频与首末帧动画、Ref2VA 多模态参考（参考图/参考视频/音频轨）、加速 LoRA 堆叠与两段式 AV Latent 上采样。V2 采样器支持可复用的 Runtime/Window/Preview 设置节点、实时预览、VRAM 预算控制与 Spark-H3 注意力开关。Windows 与 Linux 提供 v0.5.18 (cu128) 运行时包及夸克网盘离线镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FL2VA 文生视频/首末帧动画与 Ref2VA 多模态参考输入
- 加速 LoRA 堆叠与两段式 AV Latent 上采样精修
- VRAM 预算控制（auto/预设/自定义值）与 Live Preview
- 支持 euler/lcm/piflow/res_multistep 采样器与自定义 SIGMAS

## 适用场景

- 在 ComfyUI 工作流中生成带音轨的视频
- 用参考图片或视频控制生成内容（Ref2VA）
- 低显存环境下通过 VRAM 预算与窗口设置运行生成

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Generate MiniMax H3 video with audio in ComfyUI using the official Tela runtime. **Windows and Linux default to Tel
> L49: In **Tela H3 Models**, choose the **Main Model (FL2VA / Ref2VA)** that matches the connected sampler, the **Text En

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 81 --> 165
    line [88, 99, 108, 115, 124, 151, 158]
```

2026-12-10 88 → 2026-12-17 158（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `dd9486e7eb02` · [字段定义](../../DATASET.md)*
