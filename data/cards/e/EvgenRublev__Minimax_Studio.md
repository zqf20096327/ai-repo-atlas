# EvgenRublev/Minimax_Studio

⭐ 84 · TypeScript · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/EvgenRublev/Minimax_Studio) · [官网](https://t.me/Evgeny_Rublev) · 个人维护

**Windows 本地视频生成工作室：MiniMax H3 带声视频离线生成**

基于 ComfyUI 的本地 Web/Electron 工作室，围绕 MiniMax H3 模型生成带音频的电影感视频，完全离线运行。安装脚本自动部署 ComfyUI、Python、torch 与 26 个自定义节点；功能涵盖两遍式生成、参考图/视频/音频、视频续接、DLSS 放大、RIFE/FILM 补帧、面部修复与 ControlNet 运动控制，并内置 Qwen3.5 9B LLM 助手协助提示词。限定 Windows 10/11 x64 与 NVIDIA GPU（8GB+ VRAM、CUDA 12.x）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两遍式视频+音频生成（low-res → latent upscale → high-res）与 Draft 快速模式
- 内置 LLM 助手（Qwen3.5 9B，可选 Bonsai 2 27B）协助提示词与参考图理解
- DLSS 5 放大、RIFE/FILM 补帧、Tile Upscale、按人脸点击的面部修复
- 视频续接：keyframe conditioning + 参考帧锚定接缝

## 适用场景

- 在本地 NVIDIA GPU 上离线生成带声音的视频
- 用参考图/视频控制生成风格与运动轨迹
- 将已有视频续接延长或提升到 720p–2160p 分辨率

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Локальный веб-интерфейс для генерации кинематографичных видео со звуком на базе модели **MiniMax H3**. Работает полн
> L91: - **Генерация видео + аудио** — двухпроходная (low-res → latent upscale → high-res)
> L154: 5. Запускает студию в **собственном окне приложения (Electron)**: без адресной строки и табов, своя иконка и имя в

## 星数曲线

```mermaid
xychart-beta
    title "EvgenRublev/Minimax_Studio 星数(近 17 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09"]
    y-axis "stars" 50 --> 87
    line [53, 55, 58, 60, 62, 67, 69, 71, 72, 75, 77, 80, 81, 82, 83, 84, 84]
```

2026-11-10 53 → 2026-12-09 84（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `eae6f4d60a28` · [字段定义](../../DATASET.md)*
