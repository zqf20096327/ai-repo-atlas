# labagent-dev/labagent

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/labagent-dev/labagent) · [官网](https://labagent.dev) · 组织维护

**面向开发者的跨云 GPU 沙箱 CLI：一键租用与释放**

开源 CLI，在用户自己的云账号（RunPod、Lambda、Nebius、Shadeform、JarvisLabs、AWS、Azure、Google Cloud）中启动 GPU 虚拟机或容器，实时汇总各云的可用性与价格并按最低价选择，提供 JupyterLab 或 SSH 访问；用完一条命令删除全部资源以停止计费。支持 --ttl 自动删除、MIG 把一张 H100 拆分为最多 7 个隔离 GPU、统一 SSH key；另提供 MCP server 与 JSON 输出供 AI agent 调用。可选 Docker 化 web console 用于教学场景。由 BeCloudReady 维护。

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

- 一条 CLI 接入 8 个云平台，按可用性与价格租用 GPU
- --ttl 自动删除与 planned end 防止资源长期运行
- MIG 将一张 H100 拆分为最多 7 个隔离 GPU
- 内置 MCP server 与 JSON 输出，供 AI agent 启动/删除沙箱

## 适用场景

- 在不同云之间微调或部署开源模型，选当天有货的 GPU
- 给 AI agent 一个用完即删的一次性 GPU 沙箱
- 办工作坊/黑客松：一张 H100 拆成每人一个 JupyterLab
- 跨云对比同一任务的运行情况而不必学多个控制台

## 场景标签

 · 领域:AI 基础设施/云计算

## 证据(README 行号)

> L12: labagent launches GPUs in your own cloud accounts, with your keys, and deletes them when you're done. Move to anoth
> L23: - JSON output and an MCP server, so an AI agent can launch a GPU sandbox and delete it when the job is done

## 星数曲线

```mermaid
xychart-beta
    title "labagent-dev/labagent 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 43 --> 50
    line [44, 46, 47, 48, 49]
```

2026-12-24 44 → 2027-01-01 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fba6b3a10ffb` · [字段定义](../../DATASET.md)*
