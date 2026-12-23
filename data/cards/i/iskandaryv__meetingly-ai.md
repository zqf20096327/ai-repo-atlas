# iskandaryv/meetingly-ai

⭐ 674 · TypeScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/iskandaryv/meetingly-ai) · [官网](https://meetinglyai.com) · 组织维护 · 中文 README

**面试与会议中的 AI 实时应答助手，支持 Zoom/Meet/Teams**

开源桌面应用（Rust/Tauri 2 + React），在 Windows/macOS/Linux 上监听本机通话音频并在本地完成语音转写（NVIDIA Nemotron 加第二模型重写，共 28 种语言），提问出现时生成可直接口述的答案、建议问题列表与屏幕内容分析，会议结束生成纪要。窗口使用操作系统的屏幕共享保护。可用免费账户（每周 50 次回答）或自带 OpenAI/OpenRouter/Ollama 等 API key，转写可离线、无 AI 也可单独作转写工具使用。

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

- 本地语音转写 28 种语言，麦克风与通话音频分离转写
- 屏幕分析一键读取屏幕内容并作答
- Windows/macOS 屏幕共享内容保护，纯本地模式可完全离线
- 自带 key（OpenAI/OpenRouter/Ollama/任意 OpenAI 兼容端点）或免费账户

## 适用场景

- 面试时实时获得技术与行为问题答案
- 纯本地转写会议或课程并生成纪要
- 编程面试中读取屏幕上的题目获得解题思路
- 销售/客户通话中即时回应并输出后续行动清单

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: Meetingly is a free, open-source AI assistant for job interviews and live meetings on Windows, macOS and Linux. It l
> L37: - **Speech recognition on your computer.** NVIDIA Nemotron transcribes locally in 28 languages as people speak. Whe
> L119: Since 1.3.5 the desktop app is written in Rust (Tauri 2): audio capture, on-device speech recognition, AI requests

## 星数曲线

```mermaid
xychart-beta
    title "iskandaryv/meetingly-ai 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 667 --> 709
    line [670, 672, 677, 678, 679, 680, 681, 683, 684, 685, 686, 688, 694, 700, 703, 705, 706, 682, 683, 685, 670, 671, 672, 674]
```

2026-11-24 670 → 2026-12-23 674（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `0c7746794b00` · [字段定义](../../DATASET.md)*
