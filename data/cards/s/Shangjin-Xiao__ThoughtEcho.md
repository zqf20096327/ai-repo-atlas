# Shangjin-Xiao/ThoughtEcho

⭐ 51 · Dart · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Shangjin-Xiao/ThoughtEcho) · [官网](https://note.shangjinyun.cn) · 个人维护 · 中文 README

**给记录灵感和摘录的用户：AI 整理的本地优先跨平台笔记应用**

Flutter 开发的跨平台灵感笔记与摘录应用，支持 Windows/Android/iOS，数据本地存储于 SQLite。核心 AI 功能包括带跨会话长期记忆的 Thoughter agent（工具调用）、AI 问答、周期性洞察与年度报告、AI 分享卡片生成；AI 架构基于 OpenAI 兼容协议，可配置 OpenAI、DeepSeek、Ollama、Gemini、Claude 等预设。非 AI 功能覆盖富文本编辑、多媒体附件、LocalSend 局域网同步与 WebDAV 备份、生物识别隐私保护、多语言界面。AI 服务为可选项，需自行填入 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Thoughter AI agent 具备跨会话长期记忆数据库与工具调用
- OpenAI 兼容多提供商架构，预设 Ollama/OpenAI/DeepSeek/Gemini/Claude/OpenRouter/SiliconFlow
- LocalSend 局域网直传同步 + WebDAV 云备份
- 本地 SQLite 存储，API Key 经 flutter_secure_storage 加密，支持生物识别隐藏笔记

## 适用场景

- 随手记录灵感并让 AI 自动整理生成周期性回顾报告
- 网页阅读摘录并一键生成可分享的引用卡片
- 在多设备间通过局域网或 WebDAV 同步笔记数据

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L49: > **ThoughtEcho（心迹）** 是一款优雅、本地优先、AI 赋能的跨平台灵感笔记与知识摘录应用。
> L55: - 💡 **Thoughter AI Agent & Long-Term Memory**: Multi-provider AI architecture (OpenAI, DeepSeek, Ollama, Gemini, Cl
> L125:  OpenAI-compatible protocol architecture (Presets: Ollama, OpenAI, DeepSeek, Gemini, Claude, OpenRouter, SiliconFl

## 星数曲线

```mermaid
xychart-beta
    title "Shangjin-Xiao/ThoughtEcho 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-29", "2026-12-05", "2026-12-07"]
    y-axis "stars" 48 --> 52
    line [49, 51, 50, 51, 51]
```

2026-11-07 49 → 2026-12-07 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `aef954cacadc` · [字段定义](../../DATASET.md)*
