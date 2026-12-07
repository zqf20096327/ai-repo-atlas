# openai/openai-agents-js

⭐ 4,069 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/openai/openai-agents-js) · [官网](https://openai.github.io/openai-agents-js/) · 组织维护

**JS/TS 多智能体工作流与语音智能体开发框架**

OpenAI 官方的 JavaScript/TypeScript Agents SDK，用于构建多智能体工作流与语音智能体。核心概念包括：配置了指令、工具、护栏与交接的 Agent；带文件系统沙箱环境的长任务 Sandbox Agent；面向浏览器低延迟口语交互的 Realtime Agent；以及工具调用（函数/MCP/托管工具）、输入输出校验、人在环、会话历史管理与内置 tracing 追踪调试。声明为 provider-agnostic，支持 OpenAI API 及其他提供方。运行环境要求 Node.js 22+、Deno 或 Bun；文本与沙箱智能体需设置 OPENAI_API_KEY。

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

- 多智能体工作流：Agent 间以工具/Handoffs 方式委托任务
- 内置 tracing 追踪与调试 UI
- Sandbox Agent 提供文件系统沙箱（macOS/Linux 本地、Windows 走 Docker）
- Realtime Agent 支持浏览器端低延迟语音交互

## 适用场景

- 在 Node.js/Deno/Bun 应用中编排多智能体协作流程
- 构建浏览器端实时语音对话智能体
- 需要长任务沙箱执行与工作区状态的智能体工作流
- 对智能体运行做追踪、调试与优化

## 场景标签

`Agent 框架` `多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: The OpenAI Agents SDK is a lightweight yet powerful framework for building multi-agent workflows in JavaScript/TypeS
> L15: 1. **Tools**: Various Tools let agents take actions (functions, MCP, hosted tools)

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-agents-js 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3926 --> 4082
    line [3939, 3991, 4002, 4009, 4011, 4015, 4017, 4020, 4021, 4029, 4030, 4032, 4031, 4030, 4029, 4030, 4035, 4038, 4039, 4044, 4050, 4053, 4057, 4065, 4067, 4069]
```

2026-11-07 3,939 → 2026-12-07 4,069（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `16272642b1f3` · [字段定义](../../DATASET.md)*
