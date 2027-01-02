# yosbelak/comfy-studio

⭐ 4 · TypeScript · 推送 2027-01-01 · [GitHub](https://github.com/yosbelak/comfy-studio) · 个人维护

**面向 ComfyUI 用户的提示词优先图像生成工作台**

为 ComfyUI 提供免节点图的图像生成界面：内置 Krea 2 与 MiniMax H3 Image 两种引擎，支持零 LoRA 训练的多参考图身份合成、Kandinsky ImageSR 2.0 超分预设、LoRA 堆栈管理与权重调节、img2img 去噪及本地 Qwen3.5 9B 图像反推。以 ComfyUI 自定义节点、Windows Tauri 桌面应用与手机/平板 PWA 三种形态分发，内置 RTX 3090 24GB 实测的运行时长预设。完整模型、节点与硬件需求见 REQUIREMENTS.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Krea 2 / MiniMax H3 Image 双引擎与 Kandinsky ImageSR 2.0 2×/4× 超分
- 零 LoRA 训练的多参考图身份合成与 Reference Lock 预设
- 三种运行形态：ComfyUI 节点、Windows 桌面应用、可安装 PWA
- 内置 RTX 3090 24GB 实测时长的预设与自定义预设

## 适用场景

- 不想搭建 ComfyUI 节点图，直接用提示词生成图像
- 用多张参考照片合成身份且不训练 LoRA
- 通过手机或平板远程访问自建的 ComfyUI 生成界面

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L6: Pick an engine, choose a benchmarked preset, drop references or LoRAs, and press Ctrl + Enter . No node graph requir
> L26: |**1**|**Two Flagship Engines**|**Krea 2** (Turbo & RAW) and **MiniMax H3 Image** at 4 MP, with optional **Krea 2 s
> L32: |**7**|**Library & Multi-Device**|Full render library with Favorites, Reuse, and bulk delete. Runs as a ComfyUI nod

## 星数曲线

```mermaid
xychart-beta
    title "yosbelak/comfy-studio 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `194989ebc210` · [字段定义](../../DATASET.md)*
