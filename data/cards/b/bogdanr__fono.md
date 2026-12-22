# bogdanr/fono

⭐ 39 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/bogdanr/fono) · [官网](https://fono.page) · 个人维护

**Linux 本地优先的按键说话语音听写与语音助手**

单一原生程序（Rust 编写）集成语音转文字、本地语言模型、语音合成、唤醒词与声纹识别：按 F7 将所说内容输入任意焦点窗口，按 F8 听取流式语音回答。默认全部本地运行，各环节可单独切换到云服务商。安装脚本自动检测硬件并选择合适的 Whisper 模型，提供 systemd 服务器模式与 Docker 镜像，可经 Wyoming 接入 Home Assistant、经 OpenAI/Ollama 兼容 API 供编辑器等调用。Linux 为主要平台，macOS/Windows 为实验性构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- F7 听写/F8 语音问答，支持 X11 与 Wayland
- 默认本地运行，无账号无遥测，各环节可逐一切换云服务商
- 经 MCP 为 Claude Code、Codex、Cursor 等编码代理提供语音交互
- 可作 Home Assistant 的 Wyoming 语音服务与 OpenAI/Ollama 兼容 API 服务器

## 适用场景

- 在终端、浏览器、编辑器中按键说话输入文字
- 不开手通过语音向编码代理下达任务并听取结果
- 在 Home Assistant 中用自建硬件提供语音控制
- 无头服务器上作为全屋语音服务运行

## 场景标签

`语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L23: Speech-to-text, a language model, natural voices, a wake word and voice ID, in one small program. No account, no se
> L60: **An assistant that answers and acts.** The local assistant starts its answer in about ⅓ s on a laptop processor, 2

## 星数曲线

```mermaid
xychart-beta
    title "bogdanr/fono 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 32 --> 40
    line [33, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-23 33 → 2026-12-22 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `25ce91b26f80` · [字段定义](../../DATASET.md)*
