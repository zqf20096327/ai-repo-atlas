# diillson/chatcli

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/diillson/chatcli) · [官网](https://chatcli.edilsonfreitas.com/) · 个人维护

**给开发者的终端 LLM 客户端：一个二进制接入 14 家模型**

Go 编写的命令行 LLM 客户端，以单个二进制分发，可在终端、编辑器（ACP）、MCP 客户端、Telegram/Slack/Discord/WhatsApp、webhooks、gRPC 服务器与 Kubernetes 上运行并共享会话。内置 14 家 provider 与故障转移链、带 50 个工具和 allow/ask/deny 策略的 coder agent、七种质量模式（ReAct、CoVe、Self-Refine 等）与多模型交叉评审的 Mixture-of-Agents、APM 风格仪表盘、记忆/压缩与调度器。提供 Homebrew、go install 等安装方式，Apache-2.0 许可。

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

- 14 个内置 provider 单一接口，含 fallback 链与 provider 插件扩展
- coder agent：ReAct 循环 + 50 个内置工具 + 策略门控 + 影子仓库检查点
- 七种可组合质量模式（ReAct/CoVe/Self-Refine/RAG+HyDE 等）与 /moa 多模型交叉评审
- 数据 AES-256-GCM 加密存储、无遥测、签名发布与 SBOM

## 适用场景

- 在终端里用一条命令调用不同厂商的 LLM 并中途切换
- 让 coder agent 在受控策略下读写代码、跑测试并回滚检查点
- 通过 Telegram/Slack 等渠道访问同一个代理会话
- 在 Kubernetes 中运行 AIOps operator 监控负载并生成事后报告

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10:  14 LLM providers · an autonomous coder agent · a seven-pattern quality harness
> L50: - **The same brain everywhere.** The terminal, a browser UI, editors over ACP, any MCP client, Telegram, Slack, Dis
> L138: 14 built-in providers behind one interface, with a fallback chain, cross-provider reasoning control (`/thinking`) 

## 星数曲线

```mermaid
xychart-beta
    title "diillson/chatcli 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 93 --> 95
    line [94, 94]
```

2026-11-02 94 → 2026-12-05 94（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `7e1b997fe4be` · [字段定义](../../DATASET.md)*
