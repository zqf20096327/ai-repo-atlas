# hoangvvo/llm-sdk

⭐ 23 · Rust · MIT · 推送 2026-11-10 · [GitHub](https://github.com/hoangvvo/llm-sdk) · [官网](https://llm-sdk.hoangvvo.com/) · 个人维护

**JS/Rust/Go 多供应商 LLM 统一客户端与精简 agent 库**

面向构建生产 LLM 应用的开发者提供两套库：llm-sdk 通过统一 LanguageModel 接口接入多家 LLM 供应商，统一序列化格式使三种语言的服务可互操作；llm-agent 是约 500 行代码的透明 agent 运行时，以无状态 Agent 声明加运行会话的方式编排生成与工具调用，不内置隐藏提示模板。支持流式、函数调用、引用与用量/成本统计，并集成 OpenTelemetry。运行示例需自行配置 API keys。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JavaScript、Rust、Go 三语言客户端共享同一 JSON Schema，跨语言互操作
- 统一 API 接入多家供应商，支持文本/图像/音频模态与流式输出
- agent 库无隐藏提示模板与链/图抽象，核心约 500 行代码
- 按供应商口径报告 token 用量并在提供定价时计算请求成本

## 适用场景

- 在多语言服务中统一调用多家 LLM 供应商
- 以透明可控的方式构建带工具调用的 agent
- 基于 OpenTelemetry 对 LLM 调用做链路追踪与成本核算

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: `llm-sdk` is an open-source suite for building production LLM applications. It ships two libraries:
> L5: - **LLM SDK** – cross-language clients (JavaScript, Rust, Go) that talk to multiple LLM providers through one `Langu
> L6: - **LLM Agent** – a minimal, transparent agent library that orchestrates model generations and tool executions using

## 星数曲线

```mermaid
xychart-beta
    title "hoangvvo/llm-sdk 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-22 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d2c92cd9fe0c` · [字段定义](../../DATASET.md)*
