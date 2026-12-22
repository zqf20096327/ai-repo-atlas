# MieMieeeee/ComfyUI-Mie-Tela

⭐ 225 · Python · 推送 2026-12-21 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护

**ComfyUI 插件：通过 Tela 运行时生成 MiniMax H3 图像与带音频视频**

在 ComfyUI 中接入官方 Tela 运行时的自定义节点集合：可生成带音频的视频、编辑图像、替换片段中的主体、放大既有图像与视频。支持 FL2VA、Ref2VA、RefMod 引用复用、加速 LoRA、两阶段 AV Latent 放大及 Spectral/LiteCa 等采样加速路径。插件通过 Tela Check Runtime 节点管理运行时安装与更新，Windows/Linux 默认下载 cu128 或 cu134 的官方运行时包，需 FFmpeg 与 FFprobe。附带数十个示例工作流模板。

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

- 生成带音频的 H3 视频、图像编辑与主体替换（Viggle Swap/Edit）
- RefMod 可保存图像、视频帧与音频为可复用引用文件
- 支持加速 LoRA、Spectral 调度、LiteCa 步缓存与两阶段 AV Latent 放大
- Tela Check Runtime 节点负责 FFmpeg 检测与运行时安装/更新/回滚

## 适用场景

- 在 ComfyUI 工作流中生成带音频的 MiniMax H3 视频
- 对已有图像和视频进行放大或精修
- 通过 RefMod 保存角色与声音引用并跨片段续写

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L21: **New Windows and Linux installations default to Tela v0.5.25 (cu128), with cu134 also available.** Updating the pl

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 75 --> 238
    line [88, 99, 108, 115, 124, 151, 158, 176, 190, 196, 209, 225]
```

2026-12-10 88 → 2026-12-22 225（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2679db6796ed` · [字段定义](../../DATASET.md)*
