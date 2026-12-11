# FootprintAI/Containarium

⭐ 323 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/FootprintAI/Containarium) · [官网](https://containarium.dev) · 组织维护

**给 AI agent 提供持久 SSH 沙箱运行时的自托管平台**

Containarium 是一个自托管的 agent 运行时平台：为每个 agent 提供非特权容器中的持久沙箱（box），可通过 SSH 访问，状态跨运行保留。平台运行在 LXC 或 Kubernetes 后端上，管理面通过 MCP 暴露，内置 per-tenant eBPF 出口策略与审计日志，模型网关将 provider API key 与沙箱隔离。用户自带 agent（Claude Code、Cursor 等兼容 MCP 的客户端），CLI 与安装脚本在 Ubuntu 24.04 VM 上部署。Agent 不持有 kube-apiserver token，仅持有 SSH key。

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

- 每个 agent 一个持久 SSH 可达的非特权容器沙箱
- per-tenant eBPF 出口策略与审计记录的拒绝日志
- 双 MCP server：平台管理面 MCP 与箱内 agent-box MCP（shell_exec/文件操作等工具）
- Kubernetes 与 LXC 后端，GPU passthrough 支持

## 适用场景

- 给 agent 一台隔离的持久开发机，避免在本机跑安装部署
- 让 agent 在箱内长期运行任务，断线后 attach 恢复输出
- 把 agent 产出的应用暴露到公网域名
- CI 失败后保留 box 供 agent 调试

## 场景标签

 · 领域:AI 基础设施/agent 运行时

## 证据(README 行号)

> L7: **The open-source, self-hostable agent runtime for AI agents.**
> L58: That's the runtime Containarium gives you. It runs as a self-hosted
> L59: platform on LXC or Kubernetes, exposes its admin surface over MCP, and

## 星数曲线

```mermaid
xychart-beta
    title "FootprintAI/Containarium 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-10", "2026-12-11"]
    y-axis "stars" 317 --> 324
    line [318, 319, 320, 321, 323, 323]
```

2026-11-12 318 → 2026-12-11 323（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4fd20617a331` · [字段定义](../../DATASET.md)*
