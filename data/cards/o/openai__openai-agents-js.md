# openai/openai-agents-js

⭐ 4,153 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-agents-js) · [官网](https://openai.github.io/openai-agents-js/) · 组织维护

**JS/TS 多智能体工作流与语音 agent 构建框架**

OpenAI 官方的 JavaScript/TypeScript agent 框架，用于构建多 agent 工作流：核心概念包括配置了指令、工具、护栏与 handoff 的 Agent，带文件系统沙箱的 Sandbox Agent（长任务），以及面向语音低延迟交互的 Realtime Agent。内置会话历史管理、运行追踪调试、人机协同机制与输入输出校验护栏。运行于 Node.js 22+/Deno/Bun，通过 npm 安装，需在服务端配置 OPENAI_API_KEY；实时 agent 的浏览器端使用短期临时令牌连接。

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

- 多 agent 协作：Agents as tools 与 handoff 委派机制
- Sandbox Agent 提供文件系统工作区与长任务状态保持（macOS/Linux 本地、Windows 走 Docker）
- Realtime Agent 支持浏览器低延迟语音交互
- 内置 Tracing 追踪与 Guardrails 护栏

## 适用场景

- 用 TypeScript 构建多 agent 协作工作流
- 搭建浏览器端实时语音对话 agent
- 让 agent 在沙箱中操作文件系统执行长任务
- 为 agent 运行加输入输出校验与人工审核环节

## 场景标签

`Agent 框架` `多智能体` `语音 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: The OpenAI Agents SDK is a lightweight yet powerful framework for building multi-agent workflows in JavaScript/TypeS
> L13: 1. **Realtime Agents**: Low-latency agents for spoken interactions, with tools, guardrails, handoffs, and conversat

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-agents-js 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4017 --> 4165
    line [4029, 4030, 4035, 4038, 4039, 4044, 4050, 4053, 4057, 4065, 4067, 4069, 4072, 4079, 4082, 4087, 4092, 4103, 4109, 4111, 4121, 4122, 4124, 4135, 4143, 4149, 4153]
```

2026-11-25 4,029 → 2026-12-24 4,153（+124）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `791d832a1602` · [字段定义](../../DATASET.md)*
