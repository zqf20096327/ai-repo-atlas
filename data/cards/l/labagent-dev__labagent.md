# labagent-dev/labagent

⭐ 46 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/labagent-dev/labagent) · [官网](https://labagent.dev) · 组织维护

**一条命令跨云租用 GPU 的 CLI，适合 AI 开发与教学场景**

labagent 是一个跨云 GPU 租用 CLI：汇总用户持有 API key 的各云的实时报价，按价格排序后租用满足需求的实例，并交付 JupyterLab 或 SSH 访问；用一条命令即可删除实例、停止计费。支持将一块 H100 通过 MIG 切分为最多 7 个隔离 GPU，提供 JSON 输出与 MCP server 供 AI 编码代理调用。通过 pipx/pip 安装；另有基于 Docker 的可选 Web 控制台用于教学场景；公司还提供付费托管实验室服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 CLI 覆盖 RunPod、Lambda、Nebius、Shadeform、AWS、Azure、Google Cloud 的实时报价与租用
- MIG 将一块 H100 切分为最多 7 个隔离 GPU，各自带 JupyterLab
- 提供 MCP server 与 --json 输出，供 AI 编码代理创建/销毁 GPU
- YAML 定义 + 一键创建/删除，用于工作坊按小时计费

## 适用场景

- 在当天有货的云上微调或部署开源模型
- 用一套命令对比同一任务在多个云上的运行
- 给 AI 编码代理一个可安全创建和销毁的 GPU
- 工作坊/黑客松：一块 H100 拆成每人一个私有 JupyterLab

## 场景标签

 · 领域:云基础设施/GPU 资源管理

## 证据(README 行号)

> L12: labagent finds live GPU offers across clouds, rents the cheapest one that fits, and gives you JupyterLab or SSH. Wh
> L18: - JSON output and an MCP server, so AI coding agents can launch GPUs too
> L79: `console/` is an optional web console: instructors create and delete instances, participants open their notebooks, 

## 星数曲线

```mermaid
xychart-beta
    title "labagent-dev/labagent 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 43 --> 47
    line [44, 46]
```

2026-12-24 44 → 2026-12-25 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `62acd8ab7086` · [字段定义](../../DATASET.md)*
