# carbongotfound/altitude

⭐ 88 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/carbongotfound/altitude) · 个人维护

**macOS 本地优先的电脑操作助手：看屏代点代打**

面向 macOS 的开源、本地优先 computer-use 助手：按 ⌥Space 后说出或输入指令，应用读取屏幕、移动光标、点击、输入，并在应用上绘制箭头与清单，可执行填表、回邮件、整理窗口等多步任务，内置计划、逐步屏幕复核与失败重试/停止机制。模型接入方式包括 Claude Code CLI（默认）、Codex CLI、Ollama/LM Studio/llama.cpp/MLX 本地模型及多家 OpenAI 兼容 API；语音识别（Whisper）与语音回复（Kokoro）均在本地 Mac 上运行。无会话历史持久化，屏幕内容不写盘。需 macOS 14+，Apple 未公证，首次启动需手动放行。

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

- 读取屏幕后自主点击与输入，支持多步任务计划与逐步复核
- 多模型接入：Claude Code CLI、Codex CLI、Ollama/LM Studio/llama.cpp/MLX、OpenAI 兼容 API
- 本地语音链路：Whisper 识别（GPU）+ Kokoro 语音回复（28 种声音）
- 无任务历史持久化，屏幕内容不写盘，API key 存于 Keychain

## 适用场景

- 从收据照片自动填写并提交报销表单
- 语音口令整理窗口布局或查找系统设置
- 让助手持续盯页面变化直到目标达成
- 用本地模型在离线环境执行电脑操作任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Altitude is an open-source, local-first computer-use assistant for macOS. Press **⌥Space**, say or type what you
> L19: It works with any model:
> L24: Speech recognition (Whisper) and the optional spoken replies (Kokoro) run on your Mac.

## 星数曲线

```mermaid
xychart-beta
    title "carbongotfound/altitude 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 96
    line [3, 65, 69, 74, 78, 80, 83, 86, 87, 88]
```

2026-12-17 3 → 2026-12-27 88（+85）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1adf0c4025bf` · [字段定义](../../DATASET.md)*
