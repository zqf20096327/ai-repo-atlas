# NeelParekh17/TuxDive

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/NeelParekh17/TuxDive) · [官网](https://neelparekh17.github.io/TuxDive/) · 个人维护

**Ubuntu 桌面语音控制 AI agent，OpenAI Skydive 的开源替代**

面向 Ubuntu Linux 的桌面语音控制 agent：通过离线语音（faster-whisper/Parakeet STT + Kokoro-82M TTS + Silero VAD 唤醒词）驱动模型执行桌面操作，支持 GNOME Wayland 与 X11，五种运行模式（Chat/Guide/Dry-Run/Background/Drive）。通过 `vendor:model` 前缀接入任意模型，含云 API 与本地运行时。内置安全机制：危险命令需确认、截图前屏蔽密码管理器窗口、点击前像素校验、会话回放与撤销。提供 .deb 安装包与源码安装，并暴露含 9 个工具的 MCP 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线语音链路：faster-whisper/Parakeet STT、Kokoro-82M TTS、"Hey TuxDive" 唤醒词与中途插话转向
- Privacy Shield 自动在截图前涂黑密码管理器与 sudo 提示窗口，并阻止向其输入
- 五种运行模式，Drive 模式支持 X11 XTest 与 Wayland RemoteDesktop portal
- MCP 服务器（9 个工具）与 Claude Code 插件配置生成

## 适用场景

- 用语音让 AI 代为操作 Ubuntu 桌面完成邮件、消息等日常任务
- 本地模型（Ollama/vLLM/LM Studio）实现数据不出机的桌面自动化
- 无障碍场景下的免手操桌面控制
- 把桌面观察与操作能力通过 MCP 接入 Claude Code 等编程代理

## 场景标签

`GUI 自动化` `语音 Agent` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Talk to your Ubuntu desktop and it does the work.** TuxDive is a free, open-source alternative to OpenAI Skydive f
> L27: Inspired by Freefall (MIT — see THIRD_PARTY_NOTICES.md) and OpenAI Skydive, **TuxDive** pairs a native Ubuntu deskt
> L40: |**Models**|Antigravity and ChatGPT through their signed-in command line tools, OpenRouter, Gemini, Claude, OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "NeelParekh17/TuxDive 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `44daff6195b3` · [字段定义](../../DATASET.md)*
