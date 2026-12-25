# paulopierrondi/deixa

⭐ 3 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/paulopierrondi/deixa) · [官网](https://pierrondi.dev/downloads/deixa) · 个人维护

**本机优先的 macOS 会议 copilot：本地转录与引用式回答**

面向 macOS（Apple Silicon）的会议助手，不派机器人加入通话、不上传云端：通过 ScreenCaptureKit 采集系统音频与麦克风，本地 Whisper Large v3 Turbo 转录，默认用 Ollama 上的 Gemma 4 生成基于本地笔记（含 Obsidian 目录）的引用式回答、Radar 话题卡与追问建议；支持离线 Apple Vision OCR 读取粘贴截图/PDF，可生成纯 SVG 图表供会议中共享。数据仅驻内存，退出即清除。提供 Homebrew、DMG 与源码三种安装方式，DeepSeek 远程模式为可选。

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

- 本地 Whisper Large v3 Turbo 转录 + Ollama Gemma 4 回答，默认零出网
- 离线 Apple Vision OCR（PT-BR/EN）与 PDFKit 读取粘贴文件
- 可编辑校准的 Radar 话题面板与 Conduzir 追问引导
- 纯 SVG 流程图/时序图/矩阵生成与无脚本干净共享窗口

## 适用场景

- 客户会议中实时获得基于自己笔记的引用式回答
- 不想让第三方机器人加入通话又需要会议转录与纪要
- 会议中粘贴截图/PDF 并离线提取文字内容
- 通话中即时生成图表并屏幕共享给对方

## 场景标签

`知识库管理` `语音识别` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L3: **Local-first macOS meeting copilot: no bot joins your call, zero cloud recording — grounded live answers from your 
> L28: |Local transcription|Cloud API|**Whisper Large v3 Turbo** on Apple Silicon|
> L50: - Every session starts **100% local** using `gemma4:12b-it-qat` on a dedicated Ollama lane (`127.0.0.1:11435`) with

## 星数曲线

```mermaid
xychart-beta
    title "paulopierrondi/deixa 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `f56ac19b5eb6` · [字段定义](../../DATASET.md)*
