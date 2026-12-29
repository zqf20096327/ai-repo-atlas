# pathorsAI/parley

⭐ 32 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/pathorsAI/parley) · [官网](https://parley.tw) · 组织维护 · 中文 README

**本地优先的 AI 会议笔记与谈判教练应用，提供实时话术建议**

面向销售与谈判场景的开源会议应用，覆盖 macOS、Windows、iOS 与 Android。会议前生成带议程的草稿，会议中输出实时转录与下一条建议话术（无机器人加入通话），会后提取承诺、待办与开放问题并关联音频；另提供任意应用内的语音输入。支持本地运行模型（whisper.cpp、Ollama）或云端登录同步，通过 MCP 暴露 54 个工具供 Claude、ChatGPT、Cursor 等读取会议内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会议中实时转录与下一条建议话术，无机器人加入通话
- 通过 MCP 提供 54 个工具，供 Claude/ChatGPT/Cursor 读取会议
- 本地优先：whisper.cpp/Ollama 本地模型或云端托管
- 会后生成承诺、开放问题与行动项，逐条关联音频

## 适用场景

- 销售/谈判通话中获得实时话术建议并保留完整笔记
- 在任意应用中用语音代替键盘输入
- 本地模式下无需账号与 API key 运行全部模型
- 把会议记录接入 Claude 等 AI 客户端做后续处理

## 场景标签

`语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: Open-source meeting notes and voice typing for Mac, Windows, iPhone and Android.
> L29: - **During** — live transcript, the next line to say, the agenda ticked off. No bot joins the call.
> L51: |Models|whisper.cpp, Ollama, or your own keys|Hosted, no keys|

## 星数曲线

```mermaid
xychart-beta
    title "pathorsAI/parley 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12", "2026-12-28", "2026-12-29"]
    y-axis "stars" 27 --> 33
    line [28, 30, 31, 32, 32]
```

2026-11-30 28 → 2026-12-29 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `110e10647547` · [字段定义](../../DATASET.md)*
