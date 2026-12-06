# EvgenRublev/Minimax_Studio

⭐ 83 · TypeScript · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/EvgenRublev/Minimax_Studio) · [官网](https://t.me/Evgeny_Rublev) · 个人维护

**Windows 本地视频生成工作室：离线用 MiniMax H3 产出带音轨电影级视频**

面向 Windows 10/11 x64 + NVIDIA GPU（8GB+ VRAM）用户的本地视频生成工作台，通过 start.bat/install.bat 一键部署 ComfyUI、Python 3.12、torch cu130、22 个自定义节点与 Electron 桌面窗口，全程离线运行、无云与遥测。核心机制：两遍式生成（low-res→latent upscale→high-res）、参考图/视频/音频（最多 9/3/3）、内置 Qwen3.5 9B LLM 助手辅助提示词与看参考、transcribe.cpp 语音输入、ComfyUI 双内核切换（0.44+/0.33.x 回退以适配 8–12GB 显卡）。限制：模型需在 UI 内手动下载，DLSS Upscale 依赖专有 NVIDIA 运行时需手工拷贝，需 25GB 磁盘空间。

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

- 两遍式视频+音频生成，参考图/视频/音频输入与视频续写（3 机制锚定接缝）
- 内置 Qwen3.5 9B（gguf）LLM 助手，standard/bonsai/custom 三后端，可换自定义 .gguf
- DLSS 5 Upscale、Tile Upscale、RIFE/FILM 补帧、按点击选脸的 Face Refine
- start.bat 一键启动，Electron 独立窗口，关窗即停全部子进程

## 适用场景

- 在本地 NVIDIA 显卡上离线生成带音轨的电影感视频
- 用图片/视频/音频参考控制视频生成并续写长片
- 8–12GB 显存显卡通过内核回退与 VRAM 参数调优跑生成

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Локальный веб-интерфейс для генерации кинематографичных видео со звуком на базе модели **MiniMax H3**. Работает полн
> L91: - **Генерация видео + аудио** — двухпроходная (low-res → latent upscale → high-res)
> L94: - **LLM-ассистент** — по умолчанию **Qwen3.5 9B** (Q4_K_M, ~5.7 ГБ, со зрением); необязательный **Bonsai 2 27B** ск

## 星数曲线

```mermaid
xychart-beta
    title "EvgenRublev/Minimax_Studio 星数(近 19 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 27 --> 88
    line [32, 33, 48, 53, 55, 58, 60, 62, 67, 69, 71, 72, 75, 77, 80, 81, 82, 83, 83]
```

2026-11-01 32 → 2026-12-06 83（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `1b4e9b187316` · [字段定义](../../DATASET.md)*
