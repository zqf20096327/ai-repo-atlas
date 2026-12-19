# elreco/opendive

⭐ 75 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/elreco/opendive) · [官网](https://elreco.github.io/opendive/) · 个人维护

**开源桌面语音/文字控制代理，替代 OpenAI Skydive**

跨 Windows、macOS 与 Linux 的开源桌面代理，用户可通过语音或文字让 AI 读取窗口、点击控件、切换应用并输入内容。简单命令本地执行，长任务可连接 ChatGPT（经 Codex）、Gemini Live 或本地 Ollama 与 Whisper 离线运行。提供 Microsoft Store 安装包与各平台安装器，内置本地 MCP server 供 stdio 客户端使用，每个屏幕图像与桌面操作需单独批准，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音或文字控制跨应用桌面操作（读窗口、点击、切换、输入）
- 多种连接方式：ChatGPT/Codex、Gemini Live、OpenRouter 或本地 Ollama + Whisper
- 内置本地命令（如 open Firefox、scroll down）无需调用模型
- 本地 MCP server 支持 stdio 客户端，操作需逐项批准

## 适用场景

- 跨应用完成如查订单、填费用表、起草邮件的桌面流程
- 离线环境下用本地模型与 Whisper 控制电脑
- 用语音控制媒体播放等日常桌面操作
- 通过 MCP 将桌面控制接入编码代理

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: OpenDive is a free, open-source desktop agent for **Windows, macOS and Linux**. Ask it to work across the apps you a
> L100: ## OpenDive vs. OpenAI Skydive
> L102: OpenDive is an independent open-source alternative to OpenAI Skydive. You choose the model, speech engine and shar

## 星数曲线

```mermaid
xychart-beta
    title "elreco/opendive 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 45 --> 70
    line [47, 68]
```

2026-12-18 47 → 2026-12-19 68（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0d858f4b776b` · [字段定义](../../DATASET.md)*
