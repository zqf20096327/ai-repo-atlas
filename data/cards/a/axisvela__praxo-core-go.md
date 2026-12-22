# axisvela/praxo-core-go

⭐ 5 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/axisvela/praxo-core-go) · [官网](https://axisvela.github.io/praxo-core/languages/go/) · 组织维护

**给 Go 开发者的可嵌入 AI Agent 执行内核：策略控制+工具调用+检查点**

PRAXO-CORE 的 Go 参考实现，以 Go 模块形式分发，进程内运行、无需托管服务。核心能力包括带策略钩子的治理型 agent 循环、工具注册与授权、人工审批（HITL）、类型化事件、检查点与流式上下文；模型接入侧提供 OpenAI 兼容、Anthropic、Gemini 适配器。仓库同时提供 20 余个可运行示例与场景教程，并声明非托管模型、工作流引擎或安全控制器，不承诺 exactly-once 执行与生产级沙箱隔离。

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

- 带策略钩子、工具授权与 HITL 的治理型 agent 循环
- OpenAI 兼容、Anthropic、Gemini 适配器（SSE）
- 检查点保存/恢复与本地子代理委托
- MCP、OpenTelemetry、VFS、进程/WASM 插件宿主等集成接缝

## 适用场景

- 在 Go 服务中嵌入带审批与策略控制的 agent 执行内核
- 为高风险工具调用加上先授权后执行的治理路径
- 用检查点实现多轮中断-恢复的工作流
- 构建只读、拒绝路径逃逸的工作区助手

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. Go is the reference implementati
> L45: |Providers|native|OpenAI-compatible, Anthropic, and Gemini adapters with SSE|

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-go 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-11-29 4 → 2026-12-22 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4aff5f381f9a` · [字段定义](../../DATASET.md)*
