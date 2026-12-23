# routecraftjs/routecraft

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/routecraftjs/routecraft) · [官网](https://routecraft.dev/) · 组织维护

**TypeScript 能力路由框架：一次编写，供 agent/编辑器/团队复用**

以 typed route 形式封装能力的 AI 自动化平台：一条路由从 source（MCP/direct/http/cron）经操作到目的地，同一能力可作为 MCP 工具、HTTP 端点或定时任务被 agent、编辑器与团队调用。agent 本身也是路由，模型调用同样受 .authorize()/.throttle()/.retry()/.timeout()/.circuitBreaker() 约束。全部内置功能（认证、重试、缓存、MCP、ACP、shell 隔离）以插件形式提供，由 craft.config.ts 声明安装。CLI 运行于 Bun（>=1.1.0），Node 用户需编程式嵌入。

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

- 同一能力按 source 决定暴露方式：MCP 工具、HTTP 端点、定时任务
- craft-harness 示例：由可读可改的普通 route 组成的完整 agent（chat、沙箱 shell、fetch/search、记忆、调度、人工审批）
- MCP 双向支持：暴露路由为工具，也可在 agent 工具表中调用其他 MCP server 的工具
- shell() 在隔离层执行命令，含每次命令一个临时 Docker 容器，默认拒绝出网

## 适用场景

- 为团队沉淀可复用的能力路由，让多个 agent 与编辑器共享调用
- 在自己的编辑器里通过 ACP/MCP 与本地 agent 对话
- 把长任务交给后台工具运行并支持断点恢复（defer/resume）

## 场景标签

`Agent 框架` `工作流自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: Routecraft is the open source AI automation platform your teams build on together. A capability is a route: a typed
> L70: Everything Routecraft ships beyond the route grammar is a plugin: direct endpoints, retries, caching, authenticatio
> L113: - `packages/ai` – AI integrations: LLM providers, agents, embeddings, MCP server / client, ACP

## 星数曲线

```mermaid
xychart-beta
    title "routecraftjs/routecraft 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-24 37 → 2026-12-23 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `94fe7d7b49e8` · [字段定义](../../DATASET.md)*
