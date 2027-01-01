# AIAgentAndy/DeepAA

⭐ 119 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/AIAgentAndy/DeepAA) · [官网](https://deepaa.dev) · 个人维护 · 中文 README

**本地运行的 AI Agent 网关与用量成本观测工具**

以本地服务形式运行（控制台地址 http://127.0.0.1:3210），统一管理模型供应商、密钥与 Agent 接入配置，追踪 Agent 与模型间的调用链路（Session→Thread→Turn→Step），逐请求拆解 Token 输入/缓存/输出费用及计算依据；盘点各编码 Agent 本机的 Skills、MCP 服务与工具，支持跨 Agent 对比同步与模型级故障转移。内置 Codex、Claude Code、OpenCode、DeepSeek Harness、ZCode 五种预设适配，支持自定义 Agent 接入，数据仅存本机。当前支持 macOS 与 Windows，需 Node.js 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置五种编码 Agent 适配，自定义 Agent 支持 OpenAI/Anthropic 协议
- 逐请求 Token 费用拆解与积分折算公式估算
- Agent 能力盘点：Skills、MCP、工具跨 Agent 对比与一键同步
- 模型级有序故障转移与供应商余额/套餐余量聚合查看

## 适用场景

- 统一接入多家供应商并追踪编码 Agent 的每次调用
- 分析多 Agent 工作流的 Token 用量与成本构成
- 盘点各 Agent 的 Skills 与 MCP 服务并跨 Agent 同步
- 为模型配置故障转移以降低通道异常影响

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: DeepAA（Deep Agent Analytics）是开源免费、本地运行的 **AI Agent 网关与可观测分析工具**。它统一管理模型供应商、模型、密钥与 Agent 配置，追踪 Agent 与模型之间的调用链路，把用量、费
> L29: DeepAA 内置 **Codex、Claude Code、OpenCode、DeepSeek Harness、ZCode** 五种编码 Agent 的适配。也可以把第三方工具或自研应用接入为**自定义 Agent**，为每个 A

## 星数曲线

```mermaid
xychart-beta
    title "AIAgentAndy/DeepAA 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 97 --> 121
    line [109, 110, 111, 99, 100, 109, 107, 108, 114, 115, 116, 117, 119, 119]
```

2026-12-02 109 → 2027-01-01 119（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `744ae8ed06c9` · [字段定义](../../DATASET.md)*
