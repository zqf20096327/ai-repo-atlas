# mezmo/aura

⭐ 416 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/mezmo/aura) · [官网](https://www.mezmo.com/aura) · 组织维护

**可自托管部署的 SRE 智能体平台，用于生产基础设施运维**

mezmo 开源的 SRE agent 平台：通过引导式接入配置将模型连接到生产工具，由预配置的智能体团队调查事件，支持 TOML 声明式配置模型、工具、审批策略与护栏，敏感操作可要求人工审批，并导出 OpenTelemetry 追踪。可在本地终端、守护进程、Docker、Kubernetes（Helm）或以库形式嵌入 Rust 核心运行，支持气隙环境部署。以安装脚本分发发布产物。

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

- 以可版本化、可评审的 TOML 定义模型、智能体团队、提示词、工具与护栏
- 支持 OpenAI、Anthropic、Bedrock、Gemini、Ollama、OpenRouter 多模型提供方切换
- 敏感工具调用需 webhook 或对话内人工审批，失败时 fail-closed
- 通过 MCP 发现工具，A2A 与其他智能体互操作，提供 OpenAI 兼容 API

## 适用场景

- 让智能体团队在生产基础设施上调查事件并验证修复
- 在气隙或强监管环境中自托管运行 SRE 智能体
- 将智能体调查作为步骤嵌入 Kubernetes 或 Temporal 工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L2:  AURA is a production-tested SRE agent platform you can deploy in minutes.
> L53: - **Use different model providers without rebuilding workflows.** Run OpenAI, Anthropic, Bedrock, Gemini, Ollama, o
> L62: - **Interoperate or embed.** Connect AURA with other agents over A2A or embed its Rust core directly in your applic

## 星数曲线

```mermaid
xychart-beta
    title "mezmo/aura 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 411 --> 417
    line [412, 413, 414, 413, 414, 415, 414, 413, 414, 415, 416, 416]
```

2026-11-13 412 → 2026-12-12 416（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c8101be4b52d` · [字段定义](../../DATASET.md)*
