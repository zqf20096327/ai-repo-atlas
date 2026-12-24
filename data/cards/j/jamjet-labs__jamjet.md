# jamjet-labs/jamjet

⭐ 27 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/jamjet-labs/jamjet) · [官网](https://jamjet.dev) · 组织维护

**AI agent 工具调用安全层：拦截、审批、预算、审计、回放**

位于 agent 框架之下的运行时控制平面：以一份 policy.yaml 在工具调用发生前执行策略——按模式拦截危险调用（删除、支付、文件写入）、将风险动作挂起等待人工审批、按事件日志统计并施加 token/美元上限、记录哈希链签名的审计日志，并支持从检查点恢复崩溃的运行。通过适配器接入 Claude Code hook、MCP 客户端、OpenAI Agents SDK、LangChain、Spring AI 等，Python/TypeScript/Java SDK 分发，默认 SQLite 存储，Postgres 存储为预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份 policy.yaml 跨 hooks、MCP 网关与多语言 SDK 统一生效
- 带签名与哈希链的审计日志，审批可指定选项并写入状态
- run_key 幂等重启与检查点恢复，适配 serverless job
- 自带可脚本化模型，无需 API key 即可演示策略执行

## 适用场景

- agent 会写数据库或发起支付时，强制审批后再执行
- 按运行设置 token 与美元预算，防止成本失控
- 为跨多个框架的 agent 统一收集审计证据
- 长时运行 agent 崩溃后从检查点恢复

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The action-control plane for AI agents.** One policy file. One audit trail. Across hooks, guardrails, MCP gateways
> L20: JamJet sits underneath your agent (Claude Code, OpenAI Agents SDK, MCP clients, LangChain, CrewAI, ADK, Spring AI, 

## 星数曲线

```mermaid
xychart-beta
    title "jamjet-labs/jamjet 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-09", "2026-12-22", "2026-12-24"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-25 24 → 2026-12-24 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7ffb02734abe` · [字段定义](../../DATASET.md)*
