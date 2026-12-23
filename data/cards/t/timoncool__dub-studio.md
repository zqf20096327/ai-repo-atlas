# timoncool/dub-studio

⭐ 359 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/timoncool/dub-studio) · [官网](https://timoncool.github.io/dub-studio/) · 个人维护

**Windows 离线 AI 视频配音工作室：本地声音克隆+翻译+字幕**

面向 Windows 的本地视频配音工作室：将视频重配为另一语言，包含说话人声音克隆、字幕翻译、画面内文字本地化。五 种模式（完整配音/旁白/字幕/趣味改写/带说话人分离的转录）。管线由 Rust + 原生 C++/CUDA 引擎（GGUF/ONNX）构成，单文件 .exe，无 Python/torch；模型、CUDA 运行时与 ffmpeg 由应用在首次运行时下载。默认全本地运行，翻译/视觉/TTS/转录阶段可选经 OpenRouter 上云。要求 NVIDIA GPU（8GB+ VRAM），另提供 MCP 接口供 agent 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声音克隆配音：Higgs Audio v3、Qwen3-TTS 等多引擎可选
- PP-OCR 画面文字检测+模糊+样式匹配的本地化替换
- 本地开放 MCP 服务（127.0.0.1:8793），agent 可驱动全部功能
- 各阶段可在 GPU/CPU/云之间独立切换，多档量化适配 8-32GB 显存

## 适用场景

- 把视频整片配成另一种语言并保留说话人音色
- 为视频生成翻译字幕并替换画面内文字
- 生成按说话人分离的转录稿（SRT/TXT）
- 通过 Claude Code 等 agent 批量自动化配音流程

## 场景标签

`语音合成` `语音识别` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: **Free, offline AI video dubbing studio for Windows — re-voice any video into another language with a cloned voice, 
> L21: **Dub Studio** turns any video into a dubbed version in another language — **with the speaker's own voice cloned, c
> L39: While Dub Studio is open it serves MCP at `http://127.0.0.1:8793/mcp`: an agent such as Claude Code, Claude Desktop

## 星数曲线

```mermaid
xychart-beta
    title "timoncool/dub-studio 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 304 --> 364
    line [309, 310, 316, 317, 319, 320, 323, 327, 331, 334, 337, 338, 340, 343, 344, 346, 348, 350, 352, 353, 354, 357, 359, 359]
```

2026-11-24 309 → 2026-12-23 359（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `a7b9d9af071f` · [字段定义](../../DATASET.md)*
