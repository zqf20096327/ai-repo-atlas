# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**给终端用户的单二进制 LLM CLI：对话、编码代理与质量校验**

用 Go 编写的命令行 LLM 客户端，一个二进制覆盖终端、编辑器（ACP）、聊天应用、webhook、gRPC 服务器与 Kubernetes 等运行面，会话、记忆与工具跨界面共享。内置 15 个 LLM provider 接入与故障转移链；/coder 提供带 52 个工具、allow/ask/deny 策略与检查点回滚的 ReAct 编码代理；含 MoA 交叉评审、七种质量模式、实时运行仪表盘、定时 bot 与 YAML 评测套件。安装方式为 Homebrew、go install 及 Helm chart。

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

- 内置 15 个 LLM provider，单一接口切换、故障转移与提示缓存
- ReAct 编码代理：52 个内置工具、安全策略门控、shadow 仓库检查点
- 七种质量模式（Self-Refine、CoVe、Reflexion、RAG+HyDE、MoA 等）
- MCP 客户端/服务端、ACP、插件系统与 Telegram/Slack/Discord/WhatsApp 网关

## 适用场景

- 在终端与代码仓库交互式对话并让代理读写、测试代码
- 通过 Telegram/Slack 等聊天渠道运行同一个代理会话
- 在 Kubernetes 中以 operator 形式运行并生成事件处置建议
- 用 YAML 评测套件对代理输出做回归检测

## 场景标签

`编码 Agent` `聊天机器人` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L7:  One binary for AI everywhere you work:
> L47: - **Every major model, one interface.** Switch provider or model mid-conversation; fail over automatically; keep co
> L139: 15 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-11-18 94 → 2026-12-17 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `73d244db47c9` · [字段定义](../../DATASET.md)*
