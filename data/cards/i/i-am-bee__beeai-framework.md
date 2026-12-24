# i-am-bee/beeai-framework

⭐ 3,470 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/i-am-bee/beeai-framework) · [官网](http://framework.beeai.dev) · 组织维护

**给开发者用 Python/TypeScript 构建多智能体系统的框架**

BeeAI Framework 是构建智能体与多智能体系统的 Python/TypeScript 双语言框架，隶属 LF AI & Data 基金会，代码由 IBM 以开源项目形式提供（Apache 2.0）。核心机制包括：统一 Backend 接口接入多种 LLM 服务、Requirement Agent 通过规则约束跨模型行为、Workflows 编排多智能体执行流，并内置工具扩展、RAG、提示模板、记忆策略、可观测性、缓存与状态序列化。支持以 A2A、MCP 等协议在服务器上托管 agent。安装方式为 pip 或 npm，仓库提供 starter 模板与示例目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Requirement Agent 通过规则约束实现跨 LLM 的可控行为
- 统一 Backend 接口连接多种 LLM 提供方
- Workflows 编排多智能体执行流，支持 A2A/MCP 协议托管
- 内置 RAG、记忆、缓存、序列化与可观测性模块

## 适用场景

- 用 Python 或 TypeScript 快速搭建能推理、调用工具的多智能体系统
- 构建检索增强生成（RAG）应用
- 以 A2A/MCP 协议将 agent 部署为服务并与其他系统集成
- 需要对 agent 行为做事件监控、日志与错误处理的生产化场景

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: BeeAI Framework is a comprehensive toolkit for building intelligent, autonomous agents and multi-agent systems. It 
> L42: |🔌 **Backend**|Connect to any LLM provider with unified interfaces|
> L48: |🚀 **Serve**|Host agents in servers with support for multiple protocols such as A2A and MCP|

## 星数曲线

```mermaid
xychart-beta
    title "i-am-bee/beeai-framework 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3457 --> 3471
    line [3458, 3459, 3461, 3460, 3461, 3460, 3461, 3464, 3465, 3466, 3468, 3469, 3470, 3470]
```

2026-11-25 3,458 → 2026-12-24 3,470（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9900595f526e` · [字段定义](../../DATASET.md)*
