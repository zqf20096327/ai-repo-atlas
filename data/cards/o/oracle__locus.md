# oracle/locus

⭐ 30 · Python · UPL-1.0 · 推送 2026-12-27 · [GitHub](https://github.com/oracle/locus) · [官网](https://locusagents.ai/) · 组织维护

**多智能体编排 SDK：为每个关键动作提供准入门控**

Oracle 开源的 Python SDK（UPL-1.0），围绕单一 `Agent` 类组织多智能体工作流：提供八种组合形态（流水线、编排者、swarm、handoff、图、辩论、A2A 等）、工具与 MCP 接入、RAG、检查点持久化、OpenTelemetry 可观测性，并在每个有副作用的动作前设置 `admit()` 准入门控与哈希链审计日志。对 OCI Generative AI 与 Oracle Database 26ai 提供内置后端，其他模型前缀可切换。另含终端编码代理 Locus Code 与本地无 key 的演示模式。要求 Python 3.11–3.14。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八种多智能体形态运行同一 `Agent` 类并共享检查点后端
- `admit()` 准入门控：允许/人工审批/拒绝，附哈希链审计日志
- OCI Generative AI 与 Oracle Database 26ai（向量、状态、沙箱、对象存储）原生集成
- 支持 MCP 客户端与服务端、OpenTelemetry、SSE 流式与 HTTP 部署

## 适用场景

- 构建需要人工审批退款、部署或权限授予的 agent 流程
- 在 OCI 上组合多智能体：流水线、协调者、群集与 A2A 协作
- 在 Oracle Database 26ai 上做基于自有文档的 RAG 与持久化记忆
- 为编码 agent 提供沙箱 shell 并拦截危险命令

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L56: - **The agentic harness.** Tools, memory, RAG,
> L61: - **Eight multi-agent shapes.** Pipelines, fan-out,
> L230: - **Model providers.** `oci:`, `openai:` and

## 星数曲线

```mermaid
xychart-beta
    title "oracle/locus 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-29"]
    y-axis "stars" 20 --> 31
    line [21, 22, 24, 25, 26, 28, 29, 30, 30]
```

2026-12-09 21 → 2026-12-29 30（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `548349619c99` · [字段定义](../../DATASET.md)*
