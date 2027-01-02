# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**单二进制终端 LLM 客户端：接入 15 家模型商并内置 coder agent**

以 Go 编写的命令行 AI 应用：在同一接口下接入 15 家 LLM 提供商，支持会话中途切换模型与自动 fallback。内置 /coder agent（ReAct 循环、52 个内置工具、allow/ask/deny 策略与影子仓库检查点）、七种质量模式（Self-Refine、CoVe、Reflexion、RAG+HyDE、Mixture-of-Agents 交叉评审）、APM 式实时面板，以及 MCP/ACP、聊天网关、Kubernetes AIOps operator 与调度器/bot。单二进制分发，经 Cosign 签名，凭据默认 AES-256-GCM 加密存储。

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

- 15 家内置 LLM 提供商统一接口，支持中途切换与 fallback 链
- /coder agent：52 个工具、策略门控、可回退的编辑检查点
- 七模式质量 harness 与多模型交叉评审的 /moa
- 多表面共享会话：终端、浏览器 UI、编辑器、聊天网关、Kubernetes

## 适用场景

- 在终端以交互或管道方式向 LLM 提问与生成 commit message
- 让 coder agent 在受控策略下读写和测试代码
- 通过 Telegram/Slack/Discord 等渠道复用同一 agent 会话
- 在 Kubernetes 上以 operator 观测工作负载并生成事件与修复建议

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  One binary for AI everywhere you work:
> L48: - **An agent that does the work.** `/coder` reads, edits, runs and tests code under a security policy you control, 
> L140: 15 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-12-04 94 → 2027-01-02 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `72df987455d9` · [字段定义](../../DATASET.md)*
