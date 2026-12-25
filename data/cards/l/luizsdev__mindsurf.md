# luizsdev/mindsurf

⭐ 23 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/luizsdev/mindsurf) · 个人维护

**给 macOS 用户的本地语音操控电脑的开源语音助手**

面向 macOS（14+，Apple Silicon）的原生 Swift 语音代理应用：用户说话即可让软件点击、输入、滚动、读屏并执行操作。默认语音识别在本地完成（内置 Earlybird 模型，可选下载 Parakeet 语音包），简单命令不经云端、不调用模型；需要模型时由用户自选供应商并自带 API key 或 ChatGPT 计划。隐私方面默认本地处理语音、密钥存于 macOS Keychain，带默认开启的 Privacy Shield 在截图前隐藏敏感应用并遮蔽密码/卡号字段。提供 DMG 安装包与源码构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认本地语音识别，简单命令不触云端
- 支持 Anthropic/OpenAI/Gemini/OpenRouter/ChatGPT 及 OpenAI 兼容服务器（Ollama/LM Studio）
- Privacy Shield 默认隐藏密码管理器并遮蔽敏感字段
- 风险操作默认先询问确认

## 适用场景

- 语音指令直接操作 Mac 完成打开应用、浏览网页等任务
- 无障碍场景下免手操作电脑
- 需要语音内容不上传云端的本地方案
- 自带 key 灵活切换多家模型供应商

## 场景标签

`GUI 自动化` `语音 Agent` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L4:  A voice agent that actually uses your Mac. Free, open source, native Swift.
> L15: It clicks. It types. It scrolls. It closes your tabs. It reads your screen and answers. It even draws, live, with y
> L88: - Your own OpenAI-compatible server, such as Ollama or LM Studio (experimental)

## 星数曲线

```mermaid
xychart-beta
    title "luizsdev/mindsurf 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 24
    line [20, 21, 23, 23]
```

2026-12-21 20 → 2026-12-25 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `580d8b6d3de1` · [字段定义](../../DATASET.md)*
