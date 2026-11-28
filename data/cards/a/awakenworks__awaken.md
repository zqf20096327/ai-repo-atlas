# awakenworks/awaken

⭐ 102 · Rust · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/awakenworks/awaken) · [官网](https://awakenworks.github.io/awaken/) · 组织维护

**给开发者的 Rust AI agent 运行时：会话持久化、多协议接入与工具权限**

以 Rust Runtime 为核心的 agent 应用开发框架，包含本地 Console、Agent 发布、持久化 Session 与工具权限控制。通过 Managed Agents、AI SDK、AG-UI、A2A、MCP 等接口连接前端/后端，支持 Native、ACP 或远程 A2A 等执行方式；工具可配置为允许、拒绝或等待人工决策。会话历史在重连或重启后可读取，中断任务按恢复策略续行。运行可执行文件时无需 Node.js；Linux Namespace 执行需要 bwrap。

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

- 持久化 Session：重连/重启后可读取已提交的历史，中断任务按恢复策略续行
- 工具权限控制：允许/拒绝/等待人工决策（human-in-the-loop）
- 多协议接入：Managed Agents、AI SDK、AG-UI、A2A、MCP 接口
- 支持 Files、MemoryStores、Skills、定时任务、生命周期 webhook 与 Session 预算

## 适用场景

- 在自己的基础设施上构建并托管 AI agent 应用
- 前端集成 React 聊天界面并保持会话历史
- 为需要人工审批的工具调用配置权限流程
- 在 Rust 应用中嵌入 agent 执行能力

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Build and run AI agent applications on your own infrastructure.
> L84: An Agent defines published behavior; an Environment declares execution needs.
> L86: use Managed Agents; AI SDK and AG-UI connect application UIs; MCP connects tools;

## 星数曲线

```mermaid
xychart-beta
    title "awakenworks/awaken 星数(近 8 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-27", "2026-11-28"]
    y-axis "stars" 96 --> 103
    line [97, 98, 99, 97, 100, 101, 102, 102]
```

2026-10-26 97 → 2026-11-28 102（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `965cb2b7e926` · [字段定义](../../DATASET.md)*
