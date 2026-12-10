# soypanxo/stt-md

⭐ 13 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/soypanxo/stt-md) · 个人维护

**给会议与口述用户的本地转写加摘要笔记应用**

macOS 菜单栏应用（Windows 11 64 位支持会议功能），将会议录音转写为带摘要、决策与任务清单的 Markdown 笔记，并支持全局快捷键在任意应用中口述输入文本。Whisper 在本地经 Metal 转写，摘要默认走 Ollama 本地模型，也可配置 Gemini 或 OpenAI 兼容提供商；音频不离开设备，API key 存于 macOS 钥匙串。macOS 需 Apple Silicon，用 make 从源码安装；Windows 提供安装包，会议转写在 CPU 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会议录音（麦克风与系统音频分轨、可选录屏）转写并生成结构化 Markdown 笔记
- 本地 Whisper (GGML/Metal) 转写，无 API key 时全部经 Ollama 在本地运行
- 录音队列机制：应用崩溃或关机后下次启动继续处理未完成的会议
- Obsidian 模式扫描 vault 的标签与链接，丢弃模型编造的标签

## 适用场景

- 把每次会议自动转成带摘要和待办的 Markdown 笔记存入 Obsidian vault
- 在任意应用里按键口述并让模型清理文本
- 音频不出设备的本地化会议记录流程

## 场景标签

`语音识别` `知识库管理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: App de barra de menús para macOS (y, solo para reuniones, de bandeja en Windows) que convierte cada reunión en una n
> L29: - **macOS en Apple Silicon** (Whisper usa Metal). Algunas funciones piden una versión mínima: audio del sistema, ma
> L43: - **Rust 1.85+** para compilar (el crate usa edition 2024).

## 星数曲线

```mermaid
xychart-beta
    title "soypanxo/stt-md 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-05 12 → 2026-12-10 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a3e268c21796` · [字段定义](../../DATASET.md)*
