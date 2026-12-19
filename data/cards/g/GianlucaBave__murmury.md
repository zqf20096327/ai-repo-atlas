# GianlucaBave/murmury

⭐ 39 · Python · GPL-3.0 · 推送 2026-12-16 · [GitHub](https://github.com/GianlucaBave/murmury) · [官网](https://murmury.pages.dev) · 个人维护

**通话中从自有文档实时生成带出处答案的桌面 AI 助手**

面向 Mac（Apple Silicon）与 Windows 10/11 的开源通话辅助应用：通过 ScreenCaptureKit 在本机读取通话音频，用本地 Whisper 转录，仅将问题文本连同用户文档发给所选模型，实时输出逐条标注来源（页/表/单元格/时间戳）的答案；窗口经 NSWindowSharingNone 排除于屏幕共享之外，不做本地保存。支持 Anthropic/OpenAI/Gemini 等云服务 API key，或经 Ollama/LM Studio/任意 OpenAI 兼容服务器接入本地模型；提供 dmg/zip 安装包与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 答案逐条标注文档来源（页、单元格、字幕时间），文档未覆盖时明示而非猜测
- 窗口经 NSWindowSharingNone 排除于屏幕共享，提供 ScreenCaptureKit/screencapture/CGWindowListCreateImage 三途径的 0 像素检测脚本
- 本地 Whisper 转录，音频不出本机；仅问题文本与文档发送至所选服务
- 支持云 API、本机/远程 Ollama 与 LM Studio、任意 OpenAI 兼容服务器，并支持 MDM 下发托管配置

## 适用场景

- 投资人会议前把商业计划书放进去，对方提问时实时获得带出处的回答
- 客户演示中从产品规格文档即时核对细节
- 企业 IT 通过 MDM/注册表统一配置员工的模型接入策略

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L38: **A harness, not another AI.** Murmury is an audio harness for calls: it takes the call's audio, transcribes
> L39: it on your computer, runs the real questions through the model you choose with the documents you trust, and
> L6:  Live answers with their source during Zoom, Meet and Teams calls, in a window screen sharing doesn't capture.

## 星数曲线

```mermaid
xychart-beta
    title "GianlucaBave/murmury 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 26 --> 40
    line [27, 29, 30, 31, 33, 34, 36, 37, 39, 39]
```

2026-11-20 27 → 2026-12-19 39（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0e7d65cfbd0c` · [字段定义](../../DATASET.md)*
