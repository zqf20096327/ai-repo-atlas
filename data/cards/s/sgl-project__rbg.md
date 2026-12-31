# sgl-project/rbg

⭐ 326 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sgl-project/rbg) · [官网](https://rolebasedgroup.github.io/) · 组织维护 · 中文 README

**在 Kubernetes 上编排多角色 LLM 推理服务的 CRD 框架**

RoleBasedGroup (RBG) 是一个 Kubernetes 自定义 API，用于以单一单元编排分布式、有状态的 LLM 推理工作负载。它把推理服务抽象为基于角色的组（gateway→router→prefill→decode 等多角色拓扑），每个角色拥有独立 spec、生命周期与策略，通过 RoleInstance 支持原地更新，CoordinatedPolicy 控制跨角色滚动升级与扩缩容，并提供拓扑感知服务发现与 GPU-NVLink→PCIe→RDMA→VPC 的硬件亲和调度。提供 Helm 安装、kubectl-rbg CLI 及 SGLang/vLLM/Dynamo/Mooncake 的示例配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将多角色推理服务（prefill/decode 分离）作为单一有状态单元管理
- CoordinatedPolicy 跨角色协调滚动更新与扩缩容（maxSkew/progression）
- 硬件亲和调度：GPU-NVLink→PCIe→RDMA→VPC 拓扑感知
- 提供 kubectl-rbg CLI 与 standalone/leader-worker 部署模式

## 适用场景

- 在 Kubernetes 上部署 SGLang 的 prefill/decode 分离推理服务
- 多节点张量并行推理的 leader-worker 编排部署
- 对多角色推理服务做原子化的升级、扩缩容与故障恢复

## 场景标签

 · 领域:AI 基础设施/云原生编排

## 证据(README 行号)

> L10: > 🎯 A Kubernetes API for orchestrating distributed, stateful AI inference workloads with **multi-role collaboration
> L37: **RBG** treats an inference service as a **role-based group** — a topologized, stateful, coordinated multi-role org
> L144: SGLang PD-disaggregated examples in `examples/inference/`:

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/rbg 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-31"]
    y-axis "stars" 317 --> 327
    line [318, 319, 320, 322, 323, 324, 325, 326]
```

2026-12-02 318 → 2026-12-31 326（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7c03e310d3e9` · [字段定义](../../DATASET.md)*
