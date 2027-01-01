# FootprintAI/Containarium

⭐ 325 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/FootprintAI/Containarium) · [官网](https://containarium.dev) · 组织维护

**给 AI agent 提供持久隔离运行环境的自托管 runtime**

Containarium 是一个面向 AI agent 的自托管运行时平台：为每个 agent 分配一个持久、可通过 SSH 访问的非特权容器（box），支持 LXC 与 Kubernetes 后端，提供 eBPF 出口流量策略、审计日志与将 provider API key 保留在 box 之外的模型网关。平台管理接口通过 MCP 暴露，另在 box 内运行第二个 MCP 服务器（agent-box）供 agent 执行 shell 与文件操作。需 Ubuntu 24.04 VM，通过安装脚本部署。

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

- 每个 agent 一个持久 SSH 可达的非特权容器，支持 LXC 与 Kubernetes 后端
- eBPF 出口策略与审计日志，模型网关将 provider API key 隔离在 box 外
- 双 MCP 服务器架构：平台管理 MCP + box 内 agent-box（shell_exec/文件操作等工具）
- code run 任务在 box 上脱离终端持续运行，attach 可字节级精确续接输出流

## 适用场景

- 为 AI agent 提供不占用本机的持久开发与部署环境
- 限制 agent 的网络出口与爆炸半径（SSH key 而非 kube-apiserver token）
- 在远端 box 上长时间运行 agent 任务，断开后可恢复查看
- 将 box 上的应用通过域名暴露到公网（TLS 终止 + 端口转发）

## 场景标签

 · 领域:AI 基础设施/agent 运行时

## 证据(README 行号)

> L7: **The open-source, self-hostable agent runtime for AI agents.**
> L58: That's the runtime Containarium gives you. It runs as a self-hosted
> L59: platform on LXC or Kubernetes, exposes its admin surface over MCP, and

## 星数曲线

```mermaid
xychart-beta
    title "FootprintAI/Containarium 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-13", "2026-12-23", "2026-12-30", "2027-01-01"]
    y-axis "stars" 319 --> 326
    line [320, 321, 323, 325, 324, 325, 325]
```

2026-12-03 320 → 2027-01-01 325（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b7c9dc5b3036` · [字段定义](../../DATASET.md)*
