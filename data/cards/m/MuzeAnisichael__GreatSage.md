# MuzeAnisichael/GreatSage

⭐ 46 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/MuzeAnisichael/GreatSage) · 个人维护 · 中文 README

**Windows 桌面语音秘书：转写、跨会话记忆与带出处纪要**

Electron + Python 后端构成的 Windows 桌面语音秘书：同时监听麦克风与桌面音源，把会议与 Markdown 资料整理成带 `[S1]` 来源标记的纪要、待办和文档；记忆、摘要与原文跨会话保留并可修正删除；写入、打开等有副作用的操作默认需逐次确认。语音识别、语言模型与语音合成可分别配置，混用云端与本地服务；每次交互带 trace ID 审计。项目处于 alpha 阶段，提供 Windows x64 目录 ZIP、实验性 NSIS 安装器与源码运行方式，语音延迟目标尚未达到。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会议与资料整理成带来源标记的纪要，无来源条目明确标出
- 跨会话记忆：原文、结构化记忆与三层摘要均保留来源，可修正删除
- 有副作用操作默认先确认，写入和删除可撤销
- 云端/本地模型可混配：OpenRouter、OpenAI 兼容接口、Ollama

## 适用场景

- 旁听会议并生成可逐条核对出处的纪要与待办
- 跨多天接续工作，核对昨天会话中的决定与简报
- 在本地用 Ollama 等本地模型运行桌面助手

## 场景标签

`AI 助手` `语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: **会听、会记、会动手的 Windows 桌面秘书**
> L64:  - 语音识别、语言模型和语音合成可以分别配置，混用 OpenRouter、OpenAI 兼容接口、Ollama 和本地方案。

## 星数曲线

```mermaid
xychart-beta
    title "MuzeAnisichael/GreatSage 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 44 --> 68
    line [66, 47, 46, 46]
```

2026-10-31 66 → 2026-12-03 46（-20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ddd7ca32cedc` · [字段定义](../../DATASET.md)*
