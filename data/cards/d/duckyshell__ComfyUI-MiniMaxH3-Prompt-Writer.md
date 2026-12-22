# duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer

⭐ 351 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) · 个人维护

**为 ComfyUI 用户生成 MiniMax H3 视频/图像提示词的工具**

ComfyUI 扩展：将简短描述与参考媒体（图片/视频/音频）转为可编辑的 MiniMax H3 视频、图像提示词，视频模式补全时间轴、镜头运动与声音提示，支持序列拆分、逐段润色、媒体编辑与音乐歌词撰写。提示词由本地或远程模型生成，可选 Ollama、Direct GGUF、外部 llama.cpp 或 API 端点。提供 ComfyUI Manager 安装与 Windows 独立版两条路径，视频理解基于接触表而非逐帧。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 由文本与最多 9 图、3 视频、3 音频的参考媒体生成 H3 视频/图像提示词
- 本地与远程多后端：Ollama、Direct GGUF、External llama.cpp、Gemini/OpenAI/OpenRouter 等兼容端点
- Sequence 模式将一个 brief 拆分为定时片段并分别润色
- Windows 独立版可在无 ComfyUI 环境下运行

## 适用场景

- 为 MiniMax H3 视频工作流快速写出含镜头与音效的提示词
- 基于参考图/视频控制角色外观与动作的提示词编写
- 不安装 ComfyUI 时在 Windows 上单独使用提示词撰写窗口

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: H3 Prompt Writer turns a short description and optional references into an editable prompt for MiniMax H3 video and 
> L22: - Local and remote models: Ollama, Direct GGUF, External llama.cpp and API providers.
> L63: 1. Install **MiniMax H3 Prompt Writer** from ComfyUI Manager and restart ComfyUI.

## 星数曲线

```mermaid
xychart-beta
    title "duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 316 --> 354
    line [319, 322, 323, 324, 326, 328, 332, 335, 337, 338, 339, 340, 343, 344, 343, 344, 346, 348, 351, 351]
```

2026-11-23 319 → 2026-12-22 351（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3f68bda9fb24` · [字段定义](../../DATASET.md)*
