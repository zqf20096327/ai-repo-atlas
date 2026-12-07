# iskandaryv/meetingly-ai

⭐ 688 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/iskandaryv/meetingly-ai) · [官网](https://meetinglyai.com) · 个人维护 · 中文 README

**面试与会议中实时给出答案的开源桌面 AI 助手**

Electron 桌面应用，在 Zoom、Google Meet、Teams 等通话中捕获本机音频，本机完成转写并在提问瞬间在屏幕上给出可口头使用的答案；窗口对屏幕共享隐藏。语音识别默认本机运行（NVIDIA Nemotron 加第二模型复写，28 种语言），可选云端 Deepgram。支持免费账号（每周 50 次答案）或自带 OpenAI/OpenRouter/Ollama 密钥。提供 Windows 安装包、macOS (Apple Silicon/Intel)、Linux AppImage/.deb，源码 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机语音识别支持 28 种语言，可选 Deepgram 云转写
- 屏幕共享隐藏：Windows/macOS 使用系统屏幕捕获保护
- 支持自带密钥或任意 OpenAI 兼容端点（含本地 Ollama）
- 屏幕分析读取编码题并给出思路与代码

## 适用场景

- 求职面试中对行为/技术/HR 问题获得实时回答
- 编码面试中读取屏幕上的题目并生成解题思路
- 销售与客户通话中即时回应并生成后续行动报告
- 仅需本机转写会议并存为 .txt 文本，不使用 AI

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L9: Meetingly is a free, open-source AI assistant for job interviews and live meetings on Windows, macOS and Linux. It l
> L37: - **Speech recognition on your computer.** NVIDIA Nemotron transcribes locally in 28 languages as people speak. Whe
> L43: - **Your own API key, or none of ours.** Use the free plan, or point Meetingly at OpenAI, OpenRouter, a local Ollam

## 星数曲线

```mermaid
xychart-beta
    title "iskandaryv/meetingly-ai 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 285 --> 724
    line [321, 526, 576, 600, 618, 640, 661, 664, 665, 666, 667, 668, 670, 672, 677, 678, 679, 680, 681, 683, 684, 685, 686, 688, 688]
```

2026-11-07 321 → 2026-12-07 688（+367）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `ff59c8a31e3d` · [字段定义](../../DATASET.md)*
