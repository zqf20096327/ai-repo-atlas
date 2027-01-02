# we-are-singular/aml

⭐ 15 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/we-are-singular/aml) · [官网](http://agent-markup-language.com/) · 组织维护

**用 JSX 以 TypeScript 组合多 Agent 工作流的运行时框架**

AML 是一个 TypeScript/JSX 框架，用于构建 AI agent 与多 agent 应用：将指令与工具写成可复用组件，串联 agent 结果、并行运行独立 agent，并由运行时管理会话、限额、取消与资源清理。内置 provider 通过 Agent Client Protocol (ACP) 接入既有编码 agent（Claude、Codex、GitHub Copilot、GLM、OpenCode、Pi），保留其原生模型循环与工具；另提供 Sandbox 执行环境与持久化 Workspace、MCP 服务器接入、trace/日志 API。要求 Node.js 26+ 的 ESM 项目，经 npm 安装 SDK。README 声明处于活跃开发中，公开 API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 JSX 组件声明 agent 指令、工具与并行分支
- 通过 ACP 协议接入多个编码 agent，更换 provider 无需改写工作流树
- 提供 Sandbox、Workspace、MCP、FollowUp 等运行时原语
- 内置 trace 与 NDJSON 日志 API（Loki/OpenObserve/Datadog）

## 适用场景

- 构建代码审查、支持客服、研究类多 agent 工作流
- 编排多个编码 agent 并行处理文件任务
- 在 TypeScript 中组合自定义工具与 agent 会话

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent Markup Language (AML) is a TypeScript framework for building AI agents and multi-agent applications with JSX.
> L7: Compose an agent's instructions and tools as reusable components, feed one agent's result into another, and run inde
> L19: Without a shared runtime, those concerns become orchestration code tied to one provider. AML keeps the workflow dec

## 星数曲线

```mermaid
xychart-beta
    title "we-are-singular/aml 星数(近 2 点)"
    x-axis ["2026-12-09", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-09 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `35832e89e72a` · [字段定义](../../DATASET.md)*
