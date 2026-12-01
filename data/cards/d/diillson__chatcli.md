# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**终端 LLM 交互 CLI：多提供商接入、coder agent 与质量harness**

用 Go 编写的单二进制命令行应用，通过统一接口接入 14 个 LLM 提供商，支持会话中途切换模型与故障转移。核心功能包括 /coder 自主编码 agent（50 个内置工具、allow/ask/deny 策略、影子仓库检查点）、七种质量模式（ReAct、Reflexion、CoVe、RAG+HyDE、Mixture-of-Agents 交叉评审）、实时运行时仪表盘，以及 Telegram/Slack/Discord/WhatsApp 网关、gRPC 服务器和带 17 个 CRD 的 Kubernetes operator。会话与记忆经 AES-256-GCM 加密，支持 MCP/ACP 扩展。通过 Homebrew 安装，Apache-2.0 许可。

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

- 14 个内置 LLM 提供商统一接口，含 fallback 链与跨提供商推理控制
- /coder agent：ReAct 循环、50 个内置工具、策略门控与可回滚检查点
- 七种可组合质量模式，含 MoA 交叉评审与 LongMemEval 基准数据
- 终端、浏览器、编辑器（ACP）、MCP 客户端与聊天网关共享会话与记忆

## 适用场景

- 在终端与多个 LLM 提供商交互并中途切换模型
- 让 coder agent 在策略控制下读写代码、跑测试并生成提交信息
- 通过 Telegram/Slack 等聊天渠道运行同一 agent
- 在 Kubernetes 上以 operator 观测工作负载并处理事件

## 场景标签

`编码 Agent` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L47: - **Every major model, one interface.** Switch provider or model mid-conversation; fail over automatically; keep co
> L48: - **An agent that does the work.** `/coder` reads, edits, runs and tests code under a security policy you control, 
> L138: 14 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-10-29", "2026-12-01"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-10-29 94 → 2026-12-01 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `51c12e27df1b` · [字段定义](../../DATASET.md)*
