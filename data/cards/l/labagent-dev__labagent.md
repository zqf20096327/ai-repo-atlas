# labagent-dev/labagent

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/labagent-dev/labagent) · [官网](https://labagent.dev) · 组织维护

**开发者在自有云账户上一条命令租用、检测与压测 GPU**

开源 CLI（Apache-2.0），在用户自己的云账户中按当前价格与库存租用 GPU，提供健康检查、基准与压测（基于 NVIDIA DCGM、nvbandwidth、vLLM、AIPerf），支持 H100 MIG 切分、--ttl 自动删除、JSON 输出与 MCP server（供 AI agent 创建一次性 GPU 沙箱）。覆盖 RunPod、Lambda、Nebius、Shadeform、JarvisLabs、AWS、Azure、Google Cloud。安装方式为 pipx/pip。附带可选的 Docker 版 web 控制台；维护方 BeCloudReady 另提供收费的 managed labs 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条 CLI 在 8 个云上查询 GPU 实时价格与库存，按最低价租用
- GPU 健康检查、压测与 LLM 推理基准（DCGM/nvbandwidth/vLLM/AIPerf 多档 profile）
- MCP server 支持 AI agent 创建默认只读、可用 --allow 放开的一次性 GPU 沙箱
- H100 可用 MIG 切分为最多 7 个隔离 GPU，适配工作坊场景

## 适用场景

- 在有多余库存的云上临时租 GPU 微调或部署开源模型
- 把长任务跑上去之前先检测租来的 GPU 节点是否可靠
- 培训或 hackathon 中把一张 H100 切成多个 JupyterLab 分给学员

## 场景标签

 · 领域:GPU 云计算/基础设施工具

## 证据(README 行号)

> L3: Open-source CLI to rent a GPU on any cloud, check that it is healthy, and measure how fast it is.
> L12: labagent launches GPUs in your own cloud accounts, with your keys, and deletes them when you're done. Move to anoth
> L24: - JSON output and an MCP server, so an AI agent can launch a GPU sandbox and delete it when the job is done

## 星数曲线

```mermaid
xychart-beta
    title "labagent-dev/labagent 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 43 --> 50
    line [44, 46, 47, 48, 49, 49]
```

2026-12-24 44 → 2027-01-02 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bc2735090837` · [字段定义](../../DATASET.md)*
