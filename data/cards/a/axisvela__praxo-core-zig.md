# axisvela/praxo-core-zig

⭐ 3 · Zig · MIT · 推送 2026-12-06 · [GitHub](https://github.com/axisvela/praxo-core-zig) · [官网](https://axisvela.github.io/praxo-core/languages/zig/) · 组织维护

**给开发者的可嵌入 Zig agent 框架：策略、工具、事件与检查点**

PRAXO-CORE AI agent 框架契约的 Zig 0.17 实现，MIT 许可，规范契约位于 spec/，Go 为参考实现。提供 OpenAI 兼容、Anthropic、Gemini 模型适配器，MCP 客户端（stdio 与 HTTP 传输）、OpenTelemetry/Harmovela 事件汇、子 agent 委派与检索器，支持策略绑定、人工审批工具、会话检查点恢复与 SSE 流式输出。无已发布包，仅源码构建；仓库为主仓库的发现镜像。明确声明非托管模型、工作流引擎或安全控制器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生适配 OpenAI 兼容、Anthropic、Gemini 三类模型端点，支持 SSE 流式重组
- MCP 客户端支持 stdio 与 Streamable HTTP 传输
- 策略绑定身份主体、人工审批工具（HITL）与检查点保存/恢复
- 提供 15 个可运行示例与场景教程

## 适用场景

- 在 Zig 应用中嵌入带策略治理的 agent 运行时
- 需要人工审批高危写操作的工作流
- 实现子 agent 委派与会话中断恢复
- 对最终 JSON 输出做 schema 校验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. Zig 0.17 implementation of the P
> L23: - OpenAI-compatible model: native
> L101: PRAXO-CORE is not a hosted model, workflow engine, identity provider, or safety controller. Do not infer exactly-o

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-zig 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `25d72ce9e436` · [字段定义](../../DATASET.md)*
