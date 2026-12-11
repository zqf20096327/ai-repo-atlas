# routecraftjs/routecraft

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/routecraftjs/routecraft) · [官网](https://routecraft.dev/) · 组织维护

**面向团队的 TypeScript AI 自动化平台：能力即路由**

以类型化路由组织 AI 自动化能力：路由从 source 经操作到 destination，同一能力可作为 MCP 工具、本地 agent 可调用工具、HTTP 端点或定时任务运行。craft-harness 提供完整 agent 示例（chat、沙箱 shell、web fetch/search、记忆、调度、人工审批）。agent 本身也是路由，模型调用同样适用 authorize/throttle/retry/timeout/circuitBreaker。通过插件机制扩展（MCP、ACP、认证、缓存等），CLI 需 Bun >=1.1.0，Node 用户以编程方式嵌入。Apache 2.0 许可。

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

- 能力一次编写：MCP 工具、HTTP 端点、本地调用、定时任务复用同一实现
- agent 即路由：模型调用纳入 authorize/throttle/retry/timeout/circuitBreaker
- 双向 MCP：暴露路由为工具，也可调用其他 MCP 服务器工具
- defer/resume 持久化交换与隔离 shell 执行（可选每命令一次性 Docker 容器）

## 适用场景

- 为 agent 或编辑器统一暴露团队内部工具能力
- 构建带审批与持久化会话的自有 agent
- 将定时任务与 HTTP 服务统一为类型化路由

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L15: Routecraft is the open source AI automation platform your teams build on together. A capability is a route: a typed
> L113: - `packages/ai` – AI integrations: LLM providers, agents, embeddings, MCP server / client, ACP
> L70: Everything Routecraft ships beyond the route grammar is a plugin: direct endpoints, retries, caching, authenticatio

## 星数曲线

```mermaid
xychart-beta
    title "routecraftjs/routecraft 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-26", "2026-12-11"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-12 36 → 2026-12-11 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `3b2ae9f0c721` · [字段定义](../../DATASET.md)*
