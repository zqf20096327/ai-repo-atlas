# ReallyFloppyPenguin/OpenSkydive

⭐ 5 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ReallyFloppyPenguin/OpenSkydive) · [官网](https://reallyfloppypenguin.github.io/OpenSkydive/) · 个人维护

**开源 computer-use 桌面 AI agent：看屏幕替你点击输入**

开源 computer-use agent（前身为 OpenDive），用户以文字或语音下达指令，agent 持续捕获屏幕画面并代为点击与输入，模型流式输出动作即时执行。支持 Claude（经本机 Claude Code CLI）、OpenRouter 免费额度、Ollama/LM Studio 本地模型及任意 OpenAI 兼容服务；语音经本地 faster-whisper 转写。运行时驱动真实鼠标键盘，提供 Esc Esc 中止、后果性操作前可取消倒计时、沙箱显示器试运行等安全机制。提供 Windows/macOS/Linux 安装包及 Python 源码运行方式。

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

- 持续屏幕捕获，仅发送变化帧序列，动作随流式输出即时执行
- 语音输入经本地 faster-whisper 转写，或直接送音频模型
- 本地 Ollama/LM Studio 及任意 OpenAI 兼容服务器可作后端
- Esc Esc 中止、后果性操作倒计时确认、Linux 沙箱显示器

## 适用场景

- 口述任务让 agent 代为操作网页与桌面应用
- 在沙箱显示器中安全试用屏幕操作 agent
- 用本地模型在隐私环境下驱动桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **OpenSkydive is a free, open-source computer-use AI agent: you tell it what to do, by typing or speaking, and it
> L10: Linux that works with Claude, OpenRouter (including free models), Ollama, LM Studio or any OpenAI-compatible model.
> L146: |Ollama (local)|`ollama:qwen2.5vl:7b`|none|

## 星数曲线

```mermaid
xychart-beta
    title "ReallyFloppyPenguin/OpenSkydive 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5]
```

2026-12-19 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `60076ebf6403` · [字段定义](../../DATASET.md)*
