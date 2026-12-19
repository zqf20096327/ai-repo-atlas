# pyk-boo/ai-interview-helper

⭐ 30 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/pyk-boo/ai-interview-helper) · [官网](https://pyk-boo.github.io/ai-interview-helper/) · 个人维护

**面向求职者的实时 AI 面试辅助桌面应用**

Electron 桌面应用，定位为候选人一方的面试辅助工具：通过 Whisper 转录面试官提问并生成回答，支持热键截图交给视觉模型解答编程题、SQL、图表与选择题；可区分系统音频中的面试官声音与自己的麦克风，支持粘贴简历生成第一人称个性化回答，多语言回复。提供 7 个 AI 提供商接入与限速自动回退，API key 仅存本地。Windows 提供安装包与便携版，macOS/Windows 可从源码运行，需 Node.js 18+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音转文字（Whisper）+ 自动/手动两种作答模式
- 热键截图发送视觉模型解答 LeetCode/HackerRank 等编程题
- 面试官系统音频与本人麦克风的说话人分离
- 7 个 AI 提供商接入，含本地 Ollama 离线运行

## 适用场景

- 模拟面试练习生成参考答案
- 在线笔试时对屏幕上的编程题获取解题思路
- 面试前粘贴简历让回答基于个人经历生成
- 无付费 API 时用 Ollama 本地模型离线练习

## 场景标签

`AI 助手` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L21: **AI Interview Helper** is a free, open-source AI interview copilot (an AI assistant on the candidate's side, not a
> L45: |🔀 **7 AI providers**|Groq, Anthropic Claude, Google Gemini, OpenAI GPT, DeepSeek, Z.ai GLM, local Ollama, with aut

## 星数曲线

```mermaid
xychart-beta
    title "pyk-boo/ai-interview-helper 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 20 --> 31
    line [21, 22, 25, 27, 26, 27, 28, 27, 29, 30, 30]
```

2026-11-20 21 → 2026-12-19 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d4c0a485f9c8` · [字段定义](../../DATASET.md)*
