# web-casa/divemakeup

⭐ 1,607 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源桌面 AI 伴侣：看屏幕、听语音、代你操作电脑**

基于纯 Go 的桌面 AI 伴侣应用，通过语音指令查看屏幕并执行操作或指出操作路径，提供代做与演示两种模式，含四级安全模式（Full Auto/AI Auto/Approval/Read-Only）、可撤销操作、HMAC IPC 与多进程隔离架构。模型自选（BYOK）：云端语音模型、本地 llama-server/Ollama 等，并可作为 MCP 2.0 server 供其他 agent 调用。提供 macOS/Windows/Linux 安装包，约 30 MB 内存占用，无需 Electron。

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

- 语音+截图驱动的桌面操作 agent，代点击输入或圈注讲解
- 四级安全模式与独立进程审批窗口，Esc 15 ms 内收回控制
- BYOK：Qwen/Gemini/OpenAI/豆包等云端与 Ollama/llama-server 等本地模型
- 内置 MCP 2.0 server（stdio/HTTP），并提供 Skydive-Arena 基准评测

## 适用场景

- 用一句话完成邮件回复、表单填写、文件整理等桌面任务
- 学习模式下让 AI 圈注界面位置并逐步讲解操作
- 通过 MCP 将桌面操作能力接入其他 agent
- 在虚拟机中使用 Full Auto 模式批量自动操作

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L15:  An open-source AI companion for your desktop. It sees your screen, then points the way or does it for you.
> L86: ## Bring your own model
> L91: - **For other agents:** an MCP 2.0 server over `stdio` or HTTP.

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 27 --> 1750
    line [170, 674, 987, 1167, 1295, 1335, 1386, 1431, 1472, 1514, 1525, 1587, 1607]
```

2026-12-18 170 → 2026-12-31 1,607（+1,437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d37e10ae723f` · [字段定义](../../DATASET.md)*
