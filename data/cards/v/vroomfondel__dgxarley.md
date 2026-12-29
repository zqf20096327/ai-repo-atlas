# vroomfondel/dgxarley

⭐ 15 · Python · LGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/vroomfondel/dgxarley) · 个人维护

**为 DGX Spark 集群部署分布式 LLM 推理的 Ansible 配置库**

一套 Ansible playbooks，用于部署由 4 台 NVIDIA DGX Spark（ARM64）GPU 节点与 1 台 x86 控制面节点组成的 K3s 集群，面向分布式 LLM 推理。内容覆盖：硬件节点角色划分（SGLang head/worker、Ollama embedding、docling-serve）、网络架构（VLAN、OVS 桥、QSFP mesh、策略路由）、多个 Ansible 角色（系统加固、K3s 安装、K8s 工作负载与基础设施、UPS 监控、磁盘解锁、WireGuard）、Traefik 应用暴露策略，以及 Prometheus/Grafana/Loki 等监控栈。所有敏感值存放于加密 vault 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨最多 4 台 DGX Spark 的 SGLang 多节点 pipeline-parallel 推理部署
- 9 个 Ansible 角色覆盖系统加固、K3s、K8s 工作负载与基础设施
- 完整网络拓扑文档：VLAN 划分、OVS 桥、MikroTik VLAN 翻译、connmark 策略路由
- Traefik allowlist 按应用区分 lan/public 暴露与租户通配证书

## 适用场景

- 用 DGX Spark 节点搭建家庭分布式 LLM 推理集群
- 以 Ansible 一键复现 K3s 集群及其监控基础设施
- 管理多 VLAN homelab 网络与应用暴露策略

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Ansible-Repository for deploying a heterogeneous K3s cluster for distributed LLM inference,
> L122: |`k8s_dgx`|k3smaster|K8s workloads: Multus, NVIDIA device plugin, SGLang (distributed), Ollama, Open WebUI, SearXN
> L183: Multi-node pipeline-parallel setup across up to 4 DGX Sparks:

## 星数曲线

```mermaid
xychart-beta
    title "vroomfondel/dgxarley 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-18", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `211472cc322f` · [字段定义](../../DATASET.md)*
