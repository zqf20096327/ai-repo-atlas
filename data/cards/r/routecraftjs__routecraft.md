# routecraftjs/routecraft

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/routecraftjs/routecraft) · [官网](https://routecraft.dev/) · 组织维护

**团队协作构建 AI 自动化能力的 TypeScript 路由框架**

Routecraft 以类型化 TypeScript 路由封装能力：从源经操作到目标的管线，同一能力可作为 MCP 工具、HTTP 端点、定时任务或本地 agent 可调用项运行。agent 本身也是路由，模型调用与普通步骤同样适用授权、限流、重试、超时与熔断。自带 craft-harness 示例 agent（聊天、沙箱 shell、抓取、记忆、审批、调度），CLI 运行于 Bun，Node 用户可编程式嵌入。所有内置功能均以插件形式提供，未安装插件即拒绝执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一份能力代码同时作为 MCP 工具、HTTP 端点、定时任务或本地调用
- agent 是路由：授权/限流/重试/熔断同样作用于模型调用
- 内置 craft-harness 完整 agent（聊天、沙箱 shell、记忆、审批、调度）
- 插件化架构：direct/MCP/agents/ops 等均为插件，按配置声明安装

## 适用场景

- 为编辑器里的 Claude Code/Cursor 等 agent 提供团队共享的 MCP 工具
- 构建带会话、审批与持久化后台任务的自有 agent
- 将内部能力统一为 HTTP 端点与定时任务，统一授权与安全边界

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15: Routecraft is the open source AI automation platform your teams build on together. A capability is a route: a typed
> L79: - **MCP both ways.** Expose routes as tools with `mcp()` and the `mcp` plugin; call other servers' tools as `MCP(se

## 星数曲线

```mermaid
xychart-beta
    title "routecraftjs/routecraft 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-24"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-25 37 → 2026-12-24 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d1eb9668d081` · [字段定义](../../DATASET.md)*
