# MieMieeeee/ComfyUI-Mie-Tela

⭐ 176 · Python · 推送 2026-12-17 · [GitHub](https://github.com/MieMieeeee/ComfyUI-Mie-Tela) · 个人维护 · 中文 README

**ComfyUI 插件：调用 Tela 运行时生成带音频的视频与图像**

在 ComfyUI 中接入官方 Tela 运行时的自定义节点包：生成带音频的视频、按指令编辑图像、替换视频中的主体、对已有图像与视频做升采样。支持 FL2VA 文本/首尾帧生视频、Ref2VA 多参考图与音频参考、帧钉控制、六步采样加速 LoRA、原生与两段式 AV Latent 升采样、长视频分段续写，以及 Tela Check Runtime 对 FFprobe/FFmpeg 与运行时版本的检查与在线更新。提供 Windows 与 Linux 安装路径、10+ 示例工作流，README 含简体中文版。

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

- FL2VA 从文本、起始图像或首尾帧生成带音频的视频；Ref2VA 组合最多 9 张参考图、1 个引导视频与 3 路音频参考
- 帧钉（Frame pins）在指定帧号放置图像引导内容；支持自动或手动窗口的长视频分段续写
- 加速 LoRA 支持六步采样，可在单个节点堆叠多个适配器并独立设置强度
- Tela Check Runtime 分别检查 FFmpeg/FFprobe，支持在线安装或导入验证档案及运行时升级

## 适用场景

- 在 ComfyUI 里用文本或参考图生成带音频的视频
- 替换视频中的角色或物体，保持动作与时间同步
- 对已有图像和视频做独立升采样
- 按分段提示词续写生成长视频

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: ## What this plugin implements
> L13: Use the official Tela runtime in ComfyUI to generate videos with audio, edit images, replace a subject in a clip, o
> L34: ### Key Features

## 星数曲线

```mermaid
xychart-beta
    title "MieMieeeee/ComfyUI-Mie-Tela 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 80 --> 184
    line [88, 99, 108, 115, 124, 151, 158, 176]
```

2026-12-10 88 → 2026-12-18 176（+88）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `13f34770c6b9` · [字段定义](../../DATASET.md)*
