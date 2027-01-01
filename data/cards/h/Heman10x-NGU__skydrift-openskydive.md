# Heman10x-NGU/skydrift-openskydive

⭐ 23 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Heman10x-NGU/skydrift-openskydive) · [官网](https://getskydrift.pages.dev) · 个人维护

**macOS 语音与屏幕 Agent：说话即可操作 Mac 应用**

面向 macOS 14+（Apple Silicon）的语音与屏幕控制 Agent：用户说出指令，它在本机完成打开网页、点击按钮、输入文本、绘图等操作。决策分层：即时规则处理常见请求（约 8ms）、本地小模型处理近似请求、云端模型处理复杂任务；语音转文字在 Neural Engine 上离线完成。可接入已有订阅（ChatGPT/Claude/Antigravity）、API key 或本地 Ollama 模型，并可作为 MCP 工具被外部 Agent 调用。提供 DMG 安装包与源码构建两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 分层决策：规则→本地模型→云端模型，常见请求约 8ms 完成
- 语音转文字在 Apple Neural Engine 上离线运行，语音不出本机
- 安全机制：敏感操作前询问、拒绝 sudo/rm -rf/管道脚本、无遥测
- 支持以 MCP 服务形式接入 Claude Code/Codex CLI/Antigravity CLI

## 适用场景

- 用语音驱动 Mac 完成网页操作、窗口分屏、发推等日常任务
- 让 AI 读取整篇论文并生成示意图
- 在无云端订阅时用本地 Ollama 模型完全离线使用
- 把自己的 Claude/Codex Agent 接入 Mac 屏幕控制能力

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **Skydrift (OpenSkydive) is a voice and screen agent for your Mac.** You talk. It opens the page, clicks the button,
> L60:  You speak. Your Mac turns it into text. Then instant rules, a small local model, or your own AI model decide what 
> L74: |ChatGPT Plus or Pro|Sign in from the app. It uses your plan through the Codex CLI|

## 星数曲线

```mermaid
xychart-beta
    title "Heman10x-NGU/skydrift-openskydive 星数(近 8 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 25
    line [3, 13, 19, 20, 21, 22, 23, 23]
```

2026-12-18 3 → 2027-01-01 23（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d497d813a7b4` · [字段定义](../../DATASET.md)*
