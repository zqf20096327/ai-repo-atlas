# Projectmonetspace/Jester

⭐ 3 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Projectmonetspace/Jester) · [官网](https://projectmonet.org/jester/) · 个人维护

**看屏幕替你操作电脑与 Android 手机的开源 AI 助手**

Jester 是一个跨 Windows、macOS、Linux(X11) 与 Android 的桌面/手机自动化 AI 助手：读取屏幕内容后代替用户点击、输入、滚动，在既有应用中完成任务，支持语音唤醒词与并行任务/Swarm 多网页任务。模型可切换为 OpenRouter、OpenAI、Gemini、Ollama、LM Studio 或任意 OpenAI 兼容后端。内置消费确认机制：发送、购买、删除等动作需真实点击批准；支持每日/每任务费用上限。提供 Windows exe、deb、apk、macOS dmg 安装包，也可从 Python 源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读屏操作既有应用（点击/输入/滚动），支持 'show me' 只展示不点击模式
- 可接入 OpenRouter/OpenAI/Gemini/Ollama/LM Studio 及任意 OpenAI 兼容服务器，包括未审查本地模型
- 任务费用硬上限（单任务 $0.05、每日 $1.00，可改），首运行粘贴 key 即自动选模型
- Swarm 并行任务、自动研究，需 8 逻辑核/15.5 GiB 可用内存；本地最小化命令无需规划器调用

## 适用场景

- 让助手替我在 Wikipedia 等网页查资料并填入文本编辑器
- 对着电脑说'打开手机上的 WhatsApp'控制配对的 Android 手机
- 用本地模型在不联网/不计费的情况下自动化桌面操作
- 在网页弹窗要求 AI 删除账号时保持只听用户指令

## 场景标签

`AI 助手` `GUI 自动化` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Jester is a free, open-source AI assistant that sees your screen and operates your computer or Android phone for you
> L26: Jester is an app that does tasks on your screen the way you would: it looks, clicks, types and scrolls, in the apps
> L132: Any model that you can reach through OpenRouter, OpenAI, Anthropic, Gemini, Groq, Mistral, xAI, DeepSeek, Ollama, 

## 星数曲线

```mermaid
xychart-beta
    title "Projectmonetspace/Jester 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `5258c0a5a977` · [字段定义](../../DATASET.md)*
