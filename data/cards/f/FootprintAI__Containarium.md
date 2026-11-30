# FootprintAI/Containarium

⭐ 320 · Go · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/FootprintAI/Containarium) · [官网](https://containarium.dev) · 组织维护

**为 AI agent 提供持久隔离沙箱的自托管运行时**

自托管的 agent 运行时：每个 agent 在非特权容器（LXC 或 Kubernetes 后端）中获得一个可通过 SSH 持久访问的 box，状态跨运行保留。通过 eBPF 实现按租户的出口策略并记录审计日志；提供模型网关使 provider API key 不落入 box 内。管理面通过 MCP server 暴露，box 内另有 agent-box MCP server 提供 shell_exec、文件读写等工具。支持 Claude Code、Gemini、Codex、Cursor 等 MCP 客户端接入，提供 hosted 云与自托管两种路径。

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

- 每个 agent 一个持久、SSH 可达的非特权容器 box
- eBPF 出口策略、审计日志、模型网关隔离 API key
- 双 MCP server：平台管理面 + box 内 shell/文件操作工具
- agent 运行断线后可 byte-exact 重连续看日志

## 适用场景

- 给 coding agent 提供隔离的开发与验证环境
- 让 agent 部署的应用通过域名对外提供 HTTPS 服务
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
    title "FootprintAI/Containarium 星数(近 8 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 309 --> 321
    line [313, 314, 310, 317, 318, 319, 320, 320]
```

2026-10-28 313 → 2026-11-30 320（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6babd030104e` · [字段定义](../../DATASET.md)*
