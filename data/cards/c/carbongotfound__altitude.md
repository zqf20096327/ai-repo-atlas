# carbongotfound/altitude

⭐ 89 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/carbongotfound/altitude) · 个人维护

**macOS 本地优先的屏幕操作助手：看屏幕、点击、打字**

一款开源、local-first 的 macOS 原生桌面应用：用户按快捷键后用语音或文字下达指令，它读取屏幕内容并代替用户移动光标、点击、输入，还可在屏幕上绘制箭头与标注。语音识别（Whisper）与语音回复（Kokoro）均在本地 Mac 上运行。模型后端可选：Claude Code/Codex CLI 订阅、Ollama/LM Studio/llama.cpp/MLX 本地运行时，或任意 OpenAI 兼容 API。需 macOS 14+，约 150 MB 空闲内存（语音模型加载后更高）；未公证，首次启动需在系统设置中放行。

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

- 屏幕感知并代为点击/输入，支持长任务自写计划并逐步校验
- Whisper 本地语音识别 + Kokoro 本地语音回复（28 种声音）
- 多模型后端：CLI 订阅、本地运行时（Ollama/LM Studio/llama.cpp/MLX）或 API
- 无会话历史，屏幕内容不落盘；密码字段自动让用户手动输入

## 适用场景

- 说一句话让助手代为填写报销表、回复邮件
- 让助手找到系统设置开关并画箭头指引
- 整理文件夹、排列窗口等重复性桌面操作
- 本地运行模型以保持数据不出本机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Altitude is an open-source, local-first computer-use assistant for macOS. Press **⌥Space**, say or type what you
> L21: It works with any model:
> L22: - **Your coding-agent subscription:** the Claude Code CLI (the default) or the Codex CLI. No API key needed.

## 星数曲线

```mermaid
xychart-beta
    title "carbongotfound/altitude 星数(近 12 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 97
    line [3, 65, 69, 74, 78, 80, 83, 86, 87, 88, 89, 89]
```

2026-12-17 3 → 2027-01-02 89（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `232fa3fb94c9` · [字段定义](../../DATASET.md)*
