# FootprintAI/Containarium

⭐ 321 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/FootprintAI/Containarium) · [官网](https://containarium.dev) · 组织维护

**自托管 agent 运行时：给 AI agent 提供隔离的持久 SSH 沙箱**

自托管平台，为 AI agent 分配持久、可 SSH 访问的非特权容器（box），支持 LXC 与 Kubernetes 后端，提供按租户的 eBPF 出口策略、审计日志与模型网关以隔离 provider API key。管理面通过 MCP 暴露，box 内运行 agent-box MCP 服务器提供 shell_exec 与文件操作工具；配套 CLI 支持创建 box、同步 SSH 配置、在 box 内安装/运行 agent 并断线重连输出流。需要一台可 sudo 的 Ubuntu 24.04 VM。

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

- 每个 agent 一个持久 SSH 可达的非特权容器
- eBPF 每租户出口策略与审计记录的拒绝日志
- 双 MCP 服务器：平台管理面 + box 内 agent-box（shell_exec/文件操作）
- code run 断线后可字节级精确重连输出流

## 适用场景

- 给 agent 提供独立于本机的持久开发运行环境
- 限制 agent 的网络出口与爆炸半径
- 在服务器上长时间运行 agent 任务并随时回看输出
- 把 box 上运行的应用暴露到公网域名

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **The open-source, self-hostable agent runtime for AI agents.**
> L58: That's the runtime Containarium gives you. It runs as a self-hosted
> L59: platform on LXC or Kubernetes, exposes its admin surface over MCP, and

## 星数曲线

```mermaid
xychart-beta
    title "FootprintAI/Containarium 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-08"]
    y-axis "stars" 316 --> 322
    line [317, 318, 319, 320, 321, 321]
```

2026-11-08 317 → 2026-12-08 321（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `38696409ab4c` · [字段定义](../../DATASET.md)*
