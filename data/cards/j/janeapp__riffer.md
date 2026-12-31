# janeapp/riffer

⭐ 13 · Ruby · MIT · 推送 2026-12-24 · [GitHub](https://github.com/janeapp/riffer) · [官网](http://riffer.ai/) · 组织维护

**Ruby 开发者构建 AI 应用与 Agent 的框架**

面向 Ruby 开发者的 AI 应用与 Agent 构建框架，以 gem 形式分发，要求 Ruby 3.3/3.4/4.0。文档覆盖 Agent 定义与生命周期（生成、流式输出与响应）、Agent Loop 工具执行流程、工具创建与高级配置（超时、运行时、注册）、消息类型、流事件、输入/输出校验的 Guardrails、打包技能、Agent 定义的序列化持久化、OpenTelemetry 追踪，以及通过 riffer-evals 附加组件评估 Agent 质量。测试体系基于 VCR 录制/回放与各 Provider 的验收测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 定义、生命周期与 Agent Loop 工具执行流程
- Guardrails 输入/输出校验与打包 Skills 机制
- OpenTelemetry 追踪与 riffer-evals 质量评估附加组件
- VCR 录制/回放与按 Provider 的验收测试体系

## 适用场景

- 用 Ruby 构建带工具调用能力的 AI Agent 应用
- 需要输入/输出校验与流式响应的 LLM 应用开发
- 对 Agent 质量做系统性评估与追踪

## 场景标签

`Agent 框架` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: The all-in-one Ruby framework for building AI-powered applications and agents.
> L53: - Providers - LLM provider adapters

## 星数曲线

```mermaid
xychart-beta
    title "janeapp/riffer 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f02259649cd0` · [字段定义](../../DATASET.md)*
