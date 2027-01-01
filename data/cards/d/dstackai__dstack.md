# dstackai/dstack

⭐ 2,361 · Python · MPL-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/dstackai/dstack) · [官网](https://dstack.ai/docs) · 组织维护

**GPU 集群统一的算力编排与推理部署控制平面**

dstack 提供 GPU 供给与编排的统一控制平面，支持任意 GPU 云、Kubernetes 及本地集群；覆盖开发环境、训练任务、无服务器推理服务、卷管理与自动扩缩容。支持 NVIDIA、AMD、Google TPU、Tenstorrent 加速器。配置以 YAML 定义，通过 CLI、编程 API 或 AI agent 技能提交；提供 agent skills 使 Claude、Codex、Cursor 等 AI 代理可代为管理集群与提交工作负载。服务器需 Linux/macOS/Windows(WSL2)，依赖 Git 与 OpenSSH。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一控制平面：跨 GPU 云、Kubernetes、本地集群供给与管理算力
- 开箱支持 NVIDIA、AMD、Google TPU、Tenstorrent 加速器
- 提供 agent skills（npx skills add），AI 代理可代管 fleet 与提交工作负载
- 五类配置：Fleets/开发环境/任务/服务/卷，自动处理排队、扩缩容与端口转发

## 适用场景

- 在多云与本地集群上统一管理 GPU 供给与队列调度
- 将模型推理部署为安全可扩展的端点
- 为 AI 代理配置可访问的开发环境
- 在多节点集群上运行训练与批处理作业

## 场景标签

 · 领域:AI 基础设施/算力编排

## 证据(README 行号)

> L11: `dstack` is a unified control plane for GPU provisioning and orchestration that works with any GPU cloud, Kubernete
> L106: Apply the configuration via the `dstack apply` CLI command, a programmatic API, or through AI agent skills.

## 星数曲线

```mermaid
xychart-beta
    title "dstackai/dstack 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2321 --> 2364
    line [2324, 2327, 2328, 2329, 2328, 2331, 2335, 2337, 2339, 2340, 2341, 2342, 2343, 2345, 2346, 2347, 2348, 2351, 2352, 2351, 2360, 2361]
```

2026-12-02 2,324 → 2027-01-01 2,361（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `24ac8bd72bd8` · [字段定义](../../DATASET.md)*
