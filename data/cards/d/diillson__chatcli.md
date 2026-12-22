# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**终端里的多模型 LLM CLI：一个二进制接入 15 家模型提供商**

用 Go 编写的命令行 AI 客户端，单二进制运行于终端、编辑器、聊天应用、gRPC 服务器与 Kubernetes。核心机制：统一接口接入 15 家 LLM 提供商并支持会话中途切换与自动故障转移；内置 ReAct 循环的 coder agent（52 个工具、allow/ask/deny 策略、影子仓库检查点）；七种质量模式（Self-Refine、CoVe、Reflexion、RAG+HyDE、Mixture-of-Agents 等）对模型输出交叉验证；长期记忆以 Obsidian vault 形式存储。安装方式为 Homebrew，更新由签名校验保障。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个内置提供商统一接口，含 fallback 链与 prompt 缓存
- coder agent：ReAct 循环 + 52 个内置工具 + 策略门控与检查点回滚
- Mixture-of-Agents 多模型互审与七种可组合质量模式
- MCP 客户端/服务器、ACP 编辑器接入、Telegram/Slack/Discord/WhatsApp 网关

## 适用场景

- 在终端里与多个 LLM 交互并按成本/时延切换模型
- 让 agent 在安全策略下读写、测试代码
- 通过 Telegram/Slack 等聊天应用使用同一个 agent
- 在 Kubernetes 上以 operator 运行 AIOps 任务

## 场景标签

`编码 Agent` `聊天机器人` `模型网关` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7:  One binary for AI everywhere you work:
> L47: - **Every major model, one interface.** Switch provider or model mid-conversation; fail over automatically; keep co
> L139: 15 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-11-23 94 → 2026-12-22 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f4df3a40e0d6` · [字段定义](../../DATASET.md)*
