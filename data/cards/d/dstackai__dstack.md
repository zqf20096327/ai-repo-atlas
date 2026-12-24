# dstackai/dstack

⭐ 2,351 · Python · MPL-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/dstackai/dstack) · [官网](https://dstack.ai/docs) · 组织维护

**为 AI 团队统一编排 GPU 云、K8s 与本地集群算力**

dstack 提供一个统一的 GPU 供给与编排控制平面，支持在 GPU 云、Kubernetes、虚拟机或裸金属集群上运行开发环境、训练任务与推理服务。通过 YAML 配置文件定义 fleets、tasks、services、volumes 等，用 CLI、API 或 AI agent skills 提交，自动管理供给、排队、自动扩缩容、网络与端口转发。支持 NVIDIA、AMD、TPU、Tenstorrent 加速器，服务器可装于 Linux/macOS/Windows(WSL 2)，需 Git 与 OpenSSH，采用 MPL 2.0 许可。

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

- 统一管理 GPU 云、Kubernetes、SSH 本地集群的计算资源
- 支持 NVIDIA/AMD/Google TPU/Tenstorrent 加速器
- 模型推理可部署为安全可扩展的 endpoints（Services）
- 提供 agent skills，Claude/Codex/Cursor 等 AI agent 可代为创建 fleet 与提交任务

## 适用场景

- 在多家 GPU 云与自有集群间统一调度训练与微调任务
- 将模型推理部署为可扩展的服务端点
- 让 AI agent 通过 skills 代管集群与提交工作负载
- 为开发环境按需供给 GPU 实例

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: `dstack` is a unified control plane for GPU provisioning and orchestration that works with any GPU cloud, Kubernete
> L84: AI agents like Claude, Codex, and Cursor can now create and manage fleets and submit workloads on your behalf.

## 星数曲线

```mermaid
xychart-beta
    title "dstackai/dstack 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2318 --> 2354
    line [2321, 2322, 2323, 2324, 2327, 2328, 2329, 2328, 2331, 2335, 2337, 2339, 2340, 2341, 2342, 2343, 2345, 2346, 2347, 2348, 2351]
```

2026-11-25 2,321 → 2026-12-24 2,351（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `cfda36702cc8` · [字段定义](../../DATASET.md)*
