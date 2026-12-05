# jaykwok/jav-sub

⭐ 64 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/jaykwok/jav-sub) · [官网](https://github.com/jaykwok/jav-sub/releases/latest) · 个人维护 · 中文 README

**给日语视频本地一键生成日文/中文/双语 SRT 字幕的 Windows 工具**

Windows 桌面工具，用户选择视频后自动执行日语语音识别、字词级时间轴对齐、翻译与 SRT 导出。翻译分本地与 API 两种模式：本地默认内置 Hy-MT3-7B Q4 模型配合 CUDA llama.cpp 运行时，自动下载部署、免费离线；API 模式走 OpenAI 兼容 Responses 接口。支持三种字幕输出（仅日文/仅译文/双语）、术语表、Netflix 规范排版、任务缓存续跑与在线一键升级。仅支持 Windows 10/11 且要求 NVIDIA 显卡 ≥8 GB 显存，不回退 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地翻译默认内置 Hy-MT3-7B Q4 + CUDA llama.cpp，自动下载部署
- Qwen3-ASR 语音识别与 CTC 字词级时间轴对齐
- API 翻译走 OpenAI 兼容 Responses 接口，支持术语表与并发调整
- 识别/翻译缓存自动复用，支持在线一键升级与中断续传

## 适用场景

- 批量给日语视频生成中文字幕，不想手动打轴
- 离线环境下给日语视频生成日文或双语字幕
- 需要按 Netflix 规范排版的双语字幕导出
- 已有 OpenRouter 等 API Key，追求整片上下文与人名消歧的翻译

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **为日语视频一键生成日文、中文或双语 SRT 字幕。** 在本机桌面窗口选好视频，自动完成日语识别、时间轴对齐、翻译（本地或 API）与字幕排版导出。
> L49: |**本地翻译（默认 · 推荐新手）**|无（自动下载 CUDA 引擎与模型）|免费 · 离线运行|开箱即用、不想配 API|

## 星数曲线

```mermaid
xychart-beta
    title "jaykwok/jav-sub 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 58 --> 65
    line [59, 60, 62, 63, 64, 64]
```

2026-11-27 59 → 2026-12-05 64（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d250fd8a056e` · [字段定义](../../DATASET.md)*
