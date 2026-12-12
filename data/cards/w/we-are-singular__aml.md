# we-are-singular/aml

⭐ 15 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/we-are-singular/aml) · [官网](http://agent-markup-language.com/) · 组织维护

**用 TypeScript+JSX 编排多 Agent 工作流的运行时框架**

AML 是一个 TypeScript 框架，用 JSX 声明式组合 AI Agent 与多 Agent 应用：将指令与工具写成可复用组件，把一个 Agent 的结果接入另一个的输入，并支持并行运行多个 Agent；运行时管理会话、预算限制、取消与资源清理。内置 provider 经 ACP（Agent Client Protocol）连接 Claude、Codex、OpenCode 等既有编码 Agent，保留其原生模型循环；不自动安装 Agent 可执行文件。当前处于首个稳定版发布前的活跃开发阶段，公共 API 与示例可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- JSX 声明式组合 Agent 指令、工具与工作流（<Agent>/<Parallel>/<Sandbox>/<Workspace> 等原语）
- 以 ACP 为会话边界接入 Claude/Codex/OpenCode/GLM/Pi 等编码 Agent，provider 可替换而无需改写工作流树
- defineTool()/defineMcpServer() 提供类型化 JavaScript 工具与 MCP 服务器接入
- 内置生命周期与 trace 事件流，支持 withTraceSpan() 应用级可观测性

## 适用场景

- 构建代码评审、支持客服、研究类多 Agent 工作流
- 需要并行运行多个专职 Agent 并汇总结果
- 对文件进行操作的自动化任务，需要 Sandbox 执行与持久文件工作区
- 在更换底层编码 Agent 时保持工作流定义不变

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent Markup Language (AML) is a TypeScript framework for building AI agents and multi-agent applications with JSX.
> L19: Without a shared runtime, those concerns become orchestration code tied to one provider. AML keeps the workflow dec
> L92: Claude, Codex, GitHub Copilot, GLM, OpenCode, and Pi use compatible ACP Agent executables. Their normal public fact

## 星数曲线

```mermaid
xychart-beta
    title "we-are-singular/aml 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-09 15 → 2026-12-12 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c15d28ba43e0` · [字段定义](../../DATASET.md)*
