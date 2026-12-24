# axisvela/praxo-core-cpp

⭐ 5 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/axisvela/praxo-core-cpp) · [官网](https://axisvela.github.io/praxo-core/languages/cpp/) · 组织维护

**给 C++ 开发者的可嵌入 AI Agent 框架（策略/工具/事件/检查点）**

PRAXO-CORE 契约的 C++20 实现，MIT 许可，Go 为参考实现、spec/ 为规范契约。提供 OpenAI 兼容、Anthropic、Gemini 模型适配器与 MCP 客户端（传输由调用方注入）、OpenTelemetry/Harmovela 事件 sink、子 agent 同步委托、检索器、工具策略作用域、人审工具（hitl）、检查点存取与 SSE 重组。带 14 个可运行示例和约 20 个限定场景教程，附边界声明：非托管模型、非工作流引擎、非安全控制器。通过 xmake 包注册表分发，本仓库为规范 monorepo 的发现镜像。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容/Anthropic/Gemini 三类模型适配器，SSE 流重组，HTTP 传输由调用方提供
- MCP 客户端、OpenTelemetry/Harmovela 事件 sink、子 agent 同步委托
- 工具策略作用域与人审（human approval）工具、检查点 allowlist 存取
- 14 个可运行示例与约 20 个限定范围场景教程

## 适用场景

- 在 C++ 应用中嵌入带策略与审批的 agent 运行时
- 接入 OpenAI 兼容端点并对工具调用做白名单限制
- 保存与恢复多轮会话的检查点
- 为 agent 流程接入 OpenTelemetry 观测 sink

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. C++20 implementation of the PRAX
> L53: |OpenAI-compatible model|native (transport seam)|`OpenAICompatible`; caller supplies HTTP and streaming transports;

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-cpp 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-21", "2026-12-24"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-11-29 4 → 2026-12-24 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `627d7eb68961` · [字段定义](../../DATASET.md)*
