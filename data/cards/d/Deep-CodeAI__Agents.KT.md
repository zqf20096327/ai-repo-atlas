# Deep-CodeAI/Agents.KT

⭐ 17 · Kotlin · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Deep-CodeAI/Agents.KT) · [官网](https://deep-code.ai) · 组织维护

**给 JVM 团队的类型化 AI Agent 运行时框架**

Agents.KT 是 JVM 上的类型化 Agent 框架：每个 Agent 声明输入/输出类型，组合错误在编译期捕获，构造期做结构校验。核心机制包括确定性权限清单、manifestHash 关联、JSONL 审计导出、防篡改工具审计账本、OTel/LangSmith/Langfuse 桥接与声明式工具策略。技能可为无 LLM 的 Kotlin lambda 或带模型的多轮工具调用循环，工具授权超出白名单即拒绝。README 明确其非合规产品、不做 OS 级沙箱、不做向量库/评测套件。经 Maven Central 分发，需 JDK 21+ 与 Kotlin 2.x。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Agent<IN, OUT> 类型契约与 6 种编译期校验的组合原语（流水线/并行/分支/论坛/交接等）
- 权限清单 + JSONL 审计导出 + ToolAuditLedger 的可审计证据链
- MCP client/server 一等工具句柄，@Generable JSON Schema 受限解码
- 8 个模型适配器走统一 ModelClient，默认本地 Ollama

## 适用场景

- 在受监管环境中部署需要可审计边界的 AI Agent 系统
- 用编译期类型检查替代运行时才发现的 Agent 组装错误
- 以 Maven 依赖接入 JVM 技术栈的团队构建多 Agent 流水线

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: Agents.KT is built for teams that need to know exactly what an AI system is allowed to do. Every agent is `Agent<IN
> L48: - **`tools(...)`** with a `model { }` block — agentic. The framework runs a multi-turn loop where the LLM picks too
> L94: - Local-first JVM execution with Ollama by default and cloud providers when you choose them.

## 星数曲线

```mermaid
xychart-beta
    title "Deep-CodeAI/Agents.KT 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-02 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `31b0585d28b8` · [字段定义](../../DATASET.md)*
