# cocoonstack/sandbox

⭐ 93 · Go · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/cocoonstack/sandbox) · [官网](https://cocoonstack.github.io/sandbox/) · 组织维护

**为 AI agent 提供快速冷启动 MicroVM 沙箱的运行设施**

在 cocoon microVM 引擎之上构建的沙箱栈，面向需要隔离执行环境的 AI agent：包含快速启动的 guest 栈、guest 内守护进程 silkd（Rust）、带预热池的每节点控制面 sandboxd（Go），以及 Go/Python SDK。预热池声明为亚毫秒级，池未命中从黄金快照克隆需数十毫秒，裸金属冷启动约 0.2–0.4 秒。另提供 MCP stdio 服务器、OpenAI Agents SDK 沙箱 provider 与 LangChain toolkit。运行前提为带 KVM 的 Linux 节点、cocoon v0.6.9+、Cloud Hypervisor 与 jq。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预热池亚毫秒级声明，快照克隆数十毫秒，冷启动约 0.2–0.4 秒
- 提供 Go 与 Python SDK、MCP stdio 服务器（sandbox-mcp）
- 提供 OpenAI Agents SDK provider 与 LangChain toolkit 集成包
- 多规格 OS 镜像：base/python/node/browser/android/e2b 等

## 适用场景

- 为 AI agent 提供隔离的代码执行沙箱
- 在 Kubernetes 集群中通过 warm pool 批量供给沙箱
- 将沙箱接入 OpenAI Agents SDK 或 LangChain 应用

## 场景标签

 · 领域:AI 基础设施/沙箱运行时

## 证据(README 行号)

> L3: MicroVM sandboxes for AI agents, built on
> L5: in-guest product daemon, a per-node control plane with warm pools, and SDKs
> L54: - `mcp/` — `sandbox-mcp`, an MCP stdio server

## 星数曲线

```mermaid
xychart-beta
    title "cocoonstack/sandbox 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-21", "2026-11-25", "2026-12-03", "2026-12-06"]
    y-axis "stars" 84 --> 94
    line [85, 87, 88, 89, 90, 91, 92, 93, 93]
```

2026-11-06 85 → 2026-12-06 93（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `dca598362f20` · [字段定义](../../DATASET.md)*
