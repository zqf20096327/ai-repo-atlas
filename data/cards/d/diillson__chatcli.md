# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**终端里的多模型 LLM CLI 客户端，带 coder agent 与质量检查框架**

Go 编写的单二进制命令行应用，通过统一接口接入 14 个 LLM 提供商，支持会话中途切换模型、自动故障转移和成本/令牌统计。内置 ReAct 循环的 /coder agent（50 个工具，带 allow/ask/deny 策略与影子仓库检查点）、Mixture-of-Agents 交叉评审、七种质量模式（Self-Refine、CoVe、Reflexion、RAG+HyDE 等）。同一 agent 可经 MCP/ACP、浏览器 UI、聊天应用网关、gRPC 服务与 Kubernetes operator 使用；数据默认 AES-256-GCM 加密。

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

- 14 个内置 LLM 提供商统一接口，含回退链与中途切换
- /coder agent：50 个工具、策略门控、可回滚检查点
- 七种质量模式与 Mixture-of-Agents 交叉评审
- 终端/浏览器/编辑器/聊天应用/K8s 共享会话与工具

## 适用场景

- 在终端与多个 LLM 提供商交互式对话或管道式单次提问
- 让 agent 在受控策略下读写、测试代码库
- 通过 Telegram/Slack/Discord/WhatsApp 网关复用同一 agent
- 在 Kubernetes 中运行带审批的运维修复 operator

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  One binary for AI everywhere you work:
> L47: - **Every major model, one interface.** Switch provider or model mid-conversation; fail over automatically; keep co
> L139: 14 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-11-13 94 → 2026-12-12 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c7d26ec059cd` · [字段定义](../../DATASET.md)*
