# axisvela/praxo-core-d

⭐ 4 · D · MIT · 推送 2026-12-04 · [GitHub](https://github.com/axisvela/praxo-core-d) · [官网](https://axisvela.github.io/praxo-core/languages/d/) · 个人维护 · 中文 README

**为 D 语言开发者提供可嵌入的 AI agent 执行框架**

PRAXO-CORE 的原生 D 实现是一个 MIT 许可的可嵌入 agent 框架：提供 agent 循环、工具注册与分发、策略钩子、HITL 审批决策、类型化事件、内存、检查点、上下文预算、中间件与 JSON Schema 校验。模型接入通过 OpenAI 兼容、Anthropic、Gemini 三个适配器完成，传输层可注入以便确定性测试。定位为执行框架而非模型提供方或托管服务，凭据、重试与持久状态由应用持有；Go 版本为参考实现，不声称完全功能对等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 循环 + 工具注册分发 + 策略钩子 + 上下文预算
- HITL 中断决策支持 approve/edit/reject/respond 四种动作，编辑后重新授权
- OpenAI 兼容、Anthropic、Gemini 适配器，传输层可注入实现确定性测试
- 仅依赖 D 标准库，发布于 DUB 注册表

## 适用场景

- 在 D 项目中嵌入带工具调用的 agent 执行循环
- 对工具调用做人工审批/编辑/拒绝的中断控制
- 通过 OTel/Harmovela 事件接收器采集 agent 运行事件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L4: native D Core: an agent loop with tool registration and dispatch, policy hooks,
> L14: - OpenAI-compatible, Anthropic, and Gemini adapters over an injectable
> L22: - Core is an execution framework, not a model provider, hosted agent service,

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-d 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-05"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-29 4 → 2026-12-05 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `84cf954044f9` · [字段定义](../../DATASET.md)*
