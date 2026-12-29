# web-casa/divemakeup

⭐ 1,525 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/web-casa/divemakeup) · [官网](https://dive.makeup) · 组织维护 · 中文 README

**开源桌面 AI 伴侣：看屏幕、代操作或指路**

跨 macOS 14+/Windows/Linux 的开源桌面 AI 伴侣，纯 Go 原生实现，约占 30 MB 内存、无 Electron。用户语音或文字下达指令后，它读取屏幕内容，提供两种模式：代用户点击输入的 Do it for me，与圈出位置逐步讲解的 Just show me。内置四档安全模式（Full Auto 至 Read-Only）、撤销回放、独立审批进程与多进程隔离架构，支持 BYOK 接入云/本地模型并提供 MCP 2.0 服务器。默认读为主，终端命令、支付与删除需先批准。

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

- 纯 Go 原生，7 个隔离进程的纵深防御架构与独立审批二进制
- 四档安全模式：Full Auto / AI Auto / Approval / Read-Only
- BYOK：Qwen、Gemini、OpenAI 等云端模型与 llama-server、Ollama、LM Studio 等本地运行时
- MCP 2.0 服务器（stdio + loopback HTTP/SSE）供其他 agent 接入

## 适用场景

- 语音指令让 AI 代为填写表单、整理文件、操作应用
- 学习模式让 AI 圈点屏幕并逐步讲解操作方法
- 以只读模式在桌面获得操作指引而不交出控制权
- 通过 MCP 让其他 agent 调用桌面操作能力

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L15:  An open-source AI companion for your desktop. It sees your screen, then points the way or does it for you.
> L54: - **Do it for me** — it clicks and types for you. Except in Full Auto, it asks first for terminal commands, payment
> L89: - **Local, at no cost:** the built-in `llama-server`, or Ollama, LM Studio, Lemonade and oMLX.

## 星数曲线

```mermaid
xychart-beta
    title "web-casa/divemakeup 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 35 --> 1660
    line [170, 674, 987, 1167, 1295, 1335, 1386, 1431, 1472, 1514, 1525, 1525]
```

2026-12-18 170 → 2026-12-29 1,525（+1,355）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aee5704f861b` · [字段定义](../../DATASET.md)*
