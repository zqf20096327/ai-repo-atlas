# The-Bazzar/SubFlow-Parakeet

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/The-Bazzar/SubFlow-Parakeet) · 个人维护 · 中文 README

**视频字幕自动化流水线与桌面工作台：识别、翻译、对轴、审校**

以结构化 JSON 为唯一主字幕源，串联下载（yt-dlp）、多引擎语音识别（Parakeet TDT ONNX / Qwen3-ASR / WhisperX）、语义翻译（AI Harness 或直连 LLM API）、MFA 声学对轴、波形审校与 HDR 硬压。提供 Tauri 2 + React + FastAPI 桌面工作台与 CLI 两种使用方式，安装脚本按硬件自动匹配运行档位（CUDA/MPS/CPU）。Windows 提供安装包与便携版，三平台可从源码安装，协议为 GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON-First 主字幕源，翻译、断句、对轴围绕同一文件原子演进
- 多引擎听录：Parakeet TDT ONNX 默认，支持 Qwen3-ASR 与 WhisperX
- 双模式翻译：AI Harness（antigravity/codex/deepseek）或直连 LLM API
- hardware.py 自动探测 CUDA/Apple MPS/CPU 并匹配运行档位

## 适用场景

- 为视频批量生成并翻译双语字幕
- 在波形审校界面精细调整时间轴与质检 CPS
- 仅需导出字幕文件而不重新压制视频
- 在无独显的轻薄本上以 CPU int8 档位运行流水线

## 场景标签

`语音识别` `AI 写作` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3:  跨平台视频字幕自动化流水线与现代桌面工作台（Tauri 2 + React 19 + FastAPI）。
> L29: - **防伤词多引擎听录**：默认搭载 **Parakeet TDT ONNX**（Silero VAD + 100ms RMS 能量谷底切窗，英文路由 `v2`、25 语种路由 `v3`，CPU 自动 `int8` 量化），支持
> L30: - **双模式语义翻译**：支持 **AI Harness**（`antigravity` / `codex` / `deepseek` 自主完成联网术语查证、审阅、翻译、断句与 `inspect-frame` 帧核查）与 **直

## 星数曲线

```mermaid
xychart-beta
    title "The-Bazzar/SubFlow-Parakeet 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bd42aabe4a98` · [字段定义](../../DATASET.md)*
