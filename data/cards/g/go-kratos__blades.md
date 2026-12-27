# go-kratos/blades

⭐ 827 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/go-kratos/blades) · [官网](https://go-kratos.dev/blades/) · 组织维护 · 中文 README

**Go 语言事件驱动的多模态 AI Agent 开发框架**

面向 Go 开发者的 Agent 框架：提供小型 Agent 接口、与具体厂商无关的模型协议、工具执行、会话历史、提示词构建、上下文压缩、策略检查、生命周期钩子及多 Agent 流程组合（顺序/并行/循环/路由/深流程）。核心模块不依赖厂商 SDK，OpenAI、Anthropic、Gemini、MCP 与 OpenTelemetry 集成放在 contrib 子模块中按需引入。要求 Go 1.26+，通过 go get 安装，MIT 许可。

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

- provider-neutral 核心：厂商集成全部位于 contrib/ 子模块，按需引入
- 事件驱动运行时：通过 event.Input/Output 覆盖流式文本、工具生命周期、回合结束等
- 多 Agent 组合：flow/ 提供顺序、并行、循环、路由与 deep 流程，任意 Agent 可包装为工具
- SKILL.md 技能渐进加载与 plugin activator 按需披露指令和工具

## 适用场景

- 在 Go 应用中以普通组件形式集成 LLM Agent
- 组合多个 Agent 完成顺序、并行或路由式工作流
- 为工具调用配置 allow/deny/ask 策略与生命周期钩子
- 通过 SKILL.md 按需加载专业指令，保持系统提示词精简

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Blades is an event-driven multimodal Agent framework for Go. It provides a small public Agent interface, a provider
> L12: The framework is designed for applications that need LLM agents as normal Go components: explicit inputs and output
> L17: - **Provider-neutral core**: OpenAI, Anthropic, Gemini, MCP, and observability integrations live in `contrib/`; the

## 星数曲线

```mermaid
xychart-beta
    title "go-kratos/blades 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-25", "2026-12-27"]
    y-axis "stars" 822 --> 828
    line [824, 823, 824, 825, 826, 827, 827]
```

2026-11-28 824 → 2026-12-27 827（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7500d4e1392c` · [字段定义](../../DATASET.md)*
