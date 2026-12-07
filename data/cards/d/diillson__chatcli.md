# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**终端里的多模型 LLM CLI：接入 14 家 provider 并内置 coder agent**

以单个 Go 二进制发布的命令行 AI 客户端：通过统一接口接入 14 个 LLM provider，支持对话中途切换模型与自动故障转移。内置 ReAct 循环的 /coder agent（50 个工具、allow/ask/deny 策略、shadow 仓库检查点）、/moa 多模型交叉评审、七种质量模式、APM 风格实时仪表盘、MCP/ACP 客户端与服务端、Telegram/Slack 等聊天网关、Kubernetes operator，以及本地加密存储的长期记忆（Obsidian vault 形式）。交互、单次管道、浏览器 UI 等多种运行面共享会话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个内置 provider 统一接口，支持 fallback 链与 prompt caching
- /coder agent：50 个工具经 allow/ask/deny 策略管控，编辑有可回退检查点
- /moa 多模型交叉评审与七模式质量 harness（Self-Refine、CoVe、RAG+HyDE 等）
- 会话/记忆/工具跨终端、浏览器、聊天应用、gRPC、Kubernetes 共享

## 适用场景

- 在终端里与多个 LLM 对话并随时切换 provider 或模型
- 让 coder agent 在受控策略下读写代码、跑测试并生成提交信息
- 通过 Telegram/Slack/Discord/WhatsApp 接入同一个 agent 会话
- 在 Kubernetes 上运行 AIOps operator 处理事故与修复提案

## 场景标签

`Agent 框架` `Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10:  14 LLM providers · an autonomous coder agent · a seven-pattern quality harness
> L138: 14 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-11-07", "2026-12-07"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-11-07 94 → 2026-12-07 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3a7093dbfac0` · [字段定义](../../DATASET.md)*
