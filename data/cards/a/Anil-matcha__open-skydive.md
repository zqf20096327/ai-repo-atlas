# Anil-matcha/open-skydive

⭐ 4,101 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Anil-matcha/open-skydive) · 个人维护

**语音/文字驱动 Mac 鼠标键盘操作的桌面自动化 agent**

跨 macOS/Windows/Linux 的开源语音与屏幕 agent：截取屏幕画面流交由规划模型生成命令，经安全门校验后执行鼠标键盘动作，形成闭环；支持 API key、本地模型及通过 Codex/Claude Code CLI 复用 ChatGPT/Claude 订阅（不读取凭证、关闭其工具）。提供 Dry-run/Background/Drive/Guide 四种模式、本地离线语音识别模型下载（parakeet/canary/whisper）、MCP server 及双重 Esc 停止等安全机制。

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

- 屏幕截图流 + 规划模型逐行生成命令的安全门执行循环
- 四种模式：Dry-run/Background/Drive/Guide，Esc 双击急停
- 本地离线语音模型（parakeet/canary/whisper）SHA-256 校验下载
- 提供 MCP server（openskydive_act 及类型化控件）

## 适用场景

- 语音口述让电脑自动打开应用、滚动、输入等桌面操作
- 任务执行前用 Dry-run 预览将要发生的动作
- 不希望截图上云时选本地模型运行
- 通过 MCP server 把桌面控制暴露给其他 agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Open Skydive: a voice-and-screen agent for macOS, Windows and Linux
> L7: Open Skydive is an open-source voice-and-screen agent. It watches your screen, listens to you (or reads what you typ
> L118: 1. A change-gated, downscaled stream of screenshots and your request go to the planner model.

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/open-skydive 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 3889 --> 4120
    line [3908, 4101]
```

2026-12-18 3,908 → 2026-12-19 4,101（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `2184a9db5445` · [字段定义](../../DATASET.md)*
