# luizsdev/mindsurf

⭐ 24 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/luizsdev/mindsurf) · 个人维护

**macOS 开源语音助手：语音指令让 AI 操作你的 Mac**

原生 Swift 编写的 macOS 语音 agent：语音识别默认在本机完成（内置 Earlybird 模型，可下载 Parakeet 语音包），简单命令不经云端直接执行，复杂请求交由用户选择的模型（Anthropic 默认 Claude Haiku，另支持 OpenAI/Gemini/OpenRouter/本地服务器）通过截屏与辅助功能权限点击、输入、滚动、操控应用。要求 Apple Silicon 与 macOS 14+，需授予麦克风、辅助功能、屏幕录制等权限，默认对高风险操作先行询问。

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

- 语音识别默认本机运行（Earlybird/可选 Parakeet 语音包）
- 简单命令不走云端，M4 Pro 上实测约 0.4-0.5 秒响应
- 支持 Anthropic/OpenAI/Gemini/OpenRouter/OpenAI 兼容本地服务器多模型
- Privacy Shield 默认对密码字段与敏感应用打码

## 适用场景

- 语音打开应用、翻页、调音量等日常 Mac 操作
- 让 AI 读取屏幕内容并总结当前页面
- 不愿使用订阅制语音助手、自带 API key 的用户

## 场景标签

`语音 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L4:  A voice agent that actually uses your Mac. Free, open source, native Swift.
> L15: It clicks. It types. It scrolls. It closes your tabs. It reads your screen and answers. It even draws, live, with y
> L83: - **Anthropic**, the default, with Claude Haiku 5.5

## 星数曲线

```mermaid
xychart-beta
    title "luizsdev/mindsurf 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 19 --> 25
    line [20, 21, 23, 24, 24]
```

2026-12-21 20 → 2027-01-02 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d41bd2ad880c` · [字段定义](../../DATASET.md)*
