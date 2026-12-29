# huggingface/hf-csi-driver

⭐ 17 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/huggingface/hf-csi-driver) · 组织维护

**在 Kubernetes Pod 中挂载 Hugging Face 仓库/桶为 FUSE 卷的 CSI 驱动**

面向 Kubernetes 集群管理员的存储驱动：将 hf-mount（Rust FUSE 文件系统）封装为 CSI 接口，使 Pod 可直接以文件系统形式读取 Hugging Face 的 bucket 与模型/数据集仓库。支持静态 PV/PVC 供给与内联临时卷，通过 Secret 传递 HF token 并可热刷新；提供 HFMount CRD 记录挂载状态、挂载 Pod 崩溃自愈、卡死卷与孤儿 FUSE 连接的周期性清扫，并输出 Prometheus 格式缓存指标。要求节点具备 FUSE、容器以 privileged 运行。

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

- 将 HF bucket/repo 挂载为 Pod 内 FUSE 卷，支持读写桶与只读仓库
- HFMount CRD 记录挂载状态，挂载 Pod 崩溃后自动重建
- 卡死卷修复器与孤儿 FUSE 连接清扫，避免 Pod 卡在 Terminating
- Prometheus 格式缓存命中/未命中指标，可经 PodMonitor 抓取

## 适用场景

- 在训练或推理 Pod 中直接读取 HF 上的模型与数据集文件
- 把 HF bucket 作为可写存储挂载进集群工作负载
- 为离线/缓存场景配置本地缓存目录与容量上限

## 场景标签

 · 领域:云原生/存储基础设施

## 证据(README 行号)

> L3: Kubernetes CSI driver for mounting Hugging Face Buckets and model/dataset repos as FUSE volumes in pods.
> L5: Wraps hf-mount (Rust FUSE filesystem) behind the CSI interface so kubelet can manage mount lifecycle automatically.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/hf-csi-driver 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f54bee77067a` · [字段定义](../../DATASET.md)*
