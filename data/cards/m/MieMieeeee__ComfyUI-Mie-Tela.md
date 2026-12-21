# MieMieeeee/ComfyUI-Mie-Tela

⭐ 209 · Python · 推送 2026-12-20 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 组织维护

**ComfyUI 插件：调用 Tela 运行时生成 MiniMax H3 带音频的图像与视频**

在 ComfyUI 中接入官方 Tela 运行时（当前 v0.5.25）的自定义节点集合，用于生成带音频的视频、编辑图像、替换片段中的主体以及对现有图像/视频进行放大。提供 FL2VA、Ref2VA、RefMod 引用管理、Spectral 光谱加速与 LiteCa 步缓存、两级 AV Latent 放大、LoRA 管理与运行时诊断（Check Runtime/Update Tela）。安装默认下载 cu128/cu134 运行时构建，支持 Windows/Linux，x86_64 自动安装，ARM64 仅可尝试自建运行时。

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

- Ref2VA 多模态引用（图/视频帧/音频）与可复用 RefMod 文件
- Spectral 加速、LiteCa 步缓存与加速度 LoRA（fold/branch 自动模式）
- Tela Check Runtime 运行时安装、更新、回滚与诊断
- 两阶段 AV Latent 放大与 RefVSR/TAEH3 原生放大支持

## 适用场景

- 在 ComfyUI 工作流中生成带音频的 H3 视频
- 对已有图片/视频做 2× 放大与画质精修
- 通过参考图与语音替换或延续视频片段中的角色

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L17: **New Windows and Linux installations default to Tela v0.5.25 (cu128), with cu134 also available.** Updating the pl

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 76 --> 221
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209]
```

2026-12-10 88 → 2026-12-21 209（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `54c4dba6264a` · [字段定义](../../DATASET.md)*
