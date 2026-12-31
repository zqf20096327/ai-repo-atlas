# bogdanr/fono

⭐ 41 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/bogdanr/fono) · [官网](https://fono.page) · 个人维护

**Linux 本地优先的按键语音听写与语音助手工具**

Rust 编写的单一本地程序，将语音转文字、本地语言模型、语音合成、唤醒词与声纹识别集成在一起：按 F7 听写文本进入焦点窗口，按 F8 获得逐句流式语音回答。默认全部在本机运行、音频与文本不出设备；每个环节可通过命令切到云端服务商。还可通过 MCP 为 Claude Code 等编码代理提供语音，并作为 Home Assistant 的 Wyoming 语音服务端。macOS/Windows 版本标注为实验性。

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

- F7 听写/F8 语音问答两键交互，支持 X11 与 Wayland
- 本地默认：Whisper 转写、llama.cpp 清理与助手、唤醒词与声纹均在本机
- 可通过 `fono use` 命令逐环节切换到十余家云服务商
- 可作无头 systemd 服务，提供 OpenAI/Ollama 兼容 API 与 Wyoming 集成

## 适用场景

- 在任意应用里按键说话代替打字输入
- 无头家庭服务器上为 Home Assistant 提供语音能力
- 给编码代理配上语音播报与语音提问

## 场景标签

`语音 Agent` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5: Press a key and speak. Fono types what you say into any app, answers out loud,
> L23: Speech-to-text, a language model, natural voices, a wake word and voice ID, in one small program. No account, no se

## 星数曲线

```mermaid
xychart-beta
    title "bogdanr/fono 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 33 --> 42
    line [34, 35, 36, 37, 38, 39, 40, 41, 41]
```

2026-12-02 34 → 2026-12-31 41（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4e1c5e43f344` · [字段定义](../../DATASET.md)*
