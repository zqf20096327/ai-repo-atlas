# gpuvortex/gpuvortex

⭐ 5 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/gpuvortex/gpuvortex) · [官网](https://gpuvortex.ai) · 组织维护 · 中文 README

**面向基础设施团队的 NVIDIA Dynamo Kubernetes 控制平面与运维界面**

用 Go 1.23 编写的 Kubernetes 控制平面，配套 React 19 的 Signal UI 运维控制台，用于注册集群、渲染并部署 NVIDIA Dynamo（DynamoGraphDeployment）推理工作负载、管理模型存储缓存与监控集群状态。支持三种部署预设（dynamo-agg/kv-router/disagg），统一 API 指向 vLLM、SGLang、TensorRT-LLM 三种引擎。编译为单个静态二进制（<50 MB），提供 StubClient 无 GPU 本地开发模式；仅支持管理员单角色认证（HMAC bearer token），无多租户门户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端确定性渲染 DynamoGraphDeployment 清单（dynamo-agg/kv-router/disagg 三种预设）
- 统一 API 支持 vLLM、SGLang、TensorRT-LLM 三种引擎并支持部署前清单预览
- 单静态二进制 + 内置纯 Go SQLite 存储，提供无 GPU 的 StubClient 本地开发模式
- 推理负载与存储/权重缓存命名空间分离，删除部署不清理模型缓存

## 适用场景

- 在 Kubernetes 上部署和管理 NVIDIA Dynamo 分布式推理拓扑
- 为多轮 Agent/RAG 场景配置 KV 路由或 prefill/decode 分离部署
- 从单一控制台监控多集群 GPU 资源与部署状态
- 无 GPU 环境下本地开发与端到端测试控制平面

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L13: **GPUVortex** is a clean-slate, admin-only Kubernetes control plane built in **Go 1.23** (`net/http`) and **React 1
> L15: Instead of bundling heavy multi-tenant SaaS layers, Python daemons, or external wrapper CLIs, GPUVortex compiles in

## 星数曲线

```mermaid
xychart-beta
    title "gpuvortex/gpuvortex 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-17 5 → 2026-12-23 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `cbf8b515a32d` · [字段定义](../../DATASET.md)*
