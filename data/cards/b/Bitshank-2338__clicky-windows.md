# Bitshank-2338/clicky-windows

⭐ 349 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Bitshank-2338/clicky-windows) · 个人维护

**Windows 屏幕感知离线 AI 助手：提问即指点讲解**

farzaa/clicky 的 Windows 移植版，基于 Python 3.11+ 与 PyQt6 的桌面应用。按住 Ctrl+Win 语音提问，应用截取屏幕交给所选视觉 LLM，通过两级网格定位在屏幕上指点目标并配箭头/圆圈标注，TTS 语音回答；支持多 Provider 运行时切换（Claude/OpenAI/Copilot/Gemini/Ollama/LM Studio），离线路径用 Ollama 与本地 whisper.cpp/Faster-Whisper；另有按应用记忆、SQLite 知识日志与间隔复习、文档拖拽上下文、OCR 兜底、课程录制与白板标注。安装版为 Windows 10/11 64 位，源码运行需克隆并 pip 安装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两级网格视觉定位：12×8 粗格 + 6×6 细格，兼容任意视觉 LLM
- 多 Provider 运行时切换（托盘秒切）与自动优先级链
- 本地 STT/TTS（whisper.cpp、Windows SAPI）实现 100% 离线运行
- Per-app 记忆、知识日志与固定间隔复习、课程 MP4+转录录制

## 适用场景

- 学新软件时对屏幕提问，让助手指点按钮并分步讲解
- 完全离线环境（本地 Ollama + whisper.cpp）使用语音助手
- 跨多个文档拖拽提问、按应用保留对话上下文
- 录制带语音讲解的课程视频并生成文字转录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: Clicky is a Windows port of farzaa/clicky (originally macOS/SwiftUI). Built with **Python 3.11+ and PyQt6**, runs fu
> L20: Works **100% offline** with Ollama or LM Studio, or plug in your Claude / OpenAI / Gemini / GitHub Copilot key for 
> L16: Clicky is a little AI buddy that **lives next to your cursor**. Hold a hotkey, ask it something about your screen, 

## 星数曲线

```mermaid
xychart-beta
    title "Bitshank-2338/clicky-windows 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 326 --> 351
    line [328, 330, 331, 332, 333, 334, 336, 338, 339, 343, 345, 344, 345, 346, 347, 349, 349]
```

2026-11-29 328 → 2026-12-28 349（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `db047f3d40a5` · [字段定义](../../DATASET.md)*
