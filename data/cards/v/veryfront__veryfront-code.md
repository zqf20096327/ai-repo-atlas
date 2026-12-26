# veryfront/veryfront-code

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/veryfront/veryfront-code) · [官网](https://veryfront.com/docs/code) · 组织维护

**面向开发者的 TypeScript/React 全栈 AI 应用与 Agent 框架**

开源全栈框架，将 React 路由、Agent、类型化工具、评测与多步工作流组织在一个基于文件的 TypeScript 项目中。提供 Agent 运行、SKILL.md 技能包、Zod 校验工具、记忆与流式响应、多 Agent 编排、带 Redis 检查点的工作流、MCP Server、沙箱执行等能力。同一项目可在 Node.js、Deno 或 Bun 上运行，可直连模型服务商或 OpenAI 兼容本地服务，支持无账户自托管；另提供托管网关与托管部署的云服务选项。提供 npm 脚手架、全局 CLI 与独立二进制安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件式项目组织中内置 Agent、工具、技能、工作流与评测
- 同一项目跨 Node.js/Deno/Bun 运行，支持 OpenAI 兼容本地服务
- MCP Server 暴露工具/提示/资源，编码 Agent 可用 MCP 工具做实时检查
- 工作流支持分支、并行、审批门与 Redis 持久检查点

## 适用场景

- 用 TypeScript 从零搭建带工具调用与聊天 UI 的 AI Agent
- 构建多步审批与并行执行的业务工作流
- 自托管部署全栈 AI 应用并托管 Agent 运行记录
- 为编码 Agent 提供 MCP 工具集成以检查路由、测试与脚手架

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: Veryfront Code is an open-source, full-stack framework that keeps React routes,
> L28: - **Agents** - Build AI agents that reason and act. Give them instructions, models, tools, skills, memory, and dura
> L44: - **Workflows** - Orchestrate multi-step AI pipelines with branching, parallel steps, approval gates, and durable R

## 星数曲线

```mermaid
xychart-beta
    title "veryfront/veryfront-code 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-26"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-27 20 → 2026-12-26 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `74968bf52557` · [字段定义](../../DATASET.md)*
