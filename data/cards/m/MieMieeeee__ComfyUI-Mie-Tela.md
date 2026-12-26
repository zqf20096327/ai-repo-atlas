# MieMieeeee/ComfyUI-Mie-Tela

⭐ 270 · Python · 推送 2026-12-25 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**在 ComfyUI 中调用 Tela 运行时生成带音频的视频与图像**

ComfyUI 自定义节点插件，通过官方 Tela 运行时实现视频生成（含音频）、图像编辑、片段内主体替换与图像/视频放大，支持 FL2VA、Ref2VA、加速 LoRA 与两阶段 AV Latent 放大。提供 FaceFix（YOLO/SAM 3 面部检测与修复）、ControlNet V2、视频续接、RefMod 参考文件复用、模型常驻与 VRAM 预算控制。Windows/Linux 使用 Tela v0.5.25（cu128 默认），v0.5.26 可选导入；仅新检测与跟踪示例需额外模型。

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

- 在 ComfyUI 中生成带音频的视频并支持局部主体替换
- FaceFix 提供自动遮罩、肖像引导与 SAM 3 面部跟踪
- RefMod 将图片、视频帧与音频存为可复用参考文件
- 模型常驻与 VRAM 预算控制，减少逐图重启渲染进程

## 适用场景

- 在 ComfyUI 工作流中生成带音轨的视频
- 对已有图片或视频做放大与画质精修
- 换装/换脸式替换片段中的主体
- 分段续接长视频并保持角色与声音一致

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI-Mie-Tela
> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **New installs and regular updates on Windows and Linux still use Tela v0.5.25** (cu128 by default, cu134 available

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 70 --> 288
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225, 232, 245, 258, 270]
```

2026-12-10 88 → 2026-12-26 270（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ac6309635421` · [字段定义](../../DATASET.md)*
