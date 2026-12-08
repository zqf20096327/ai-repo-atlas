# NVIDIA/NemoClaw

⭐ 23,165 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/NemoClaw) · [官网](https://docs.nvidia.com/nemoclaw/latest/) · 组织维护

**在 OpenShell 沙箱中安全配置与部署 AI agent 的工具**

NemoClaw Agent Configs 通过一份 YAML 声明式配置沙箱化 AI agent：选择 agent（OpenClaw/Hermes）、模型、工具与网络访问策略，经 nemoclaw plan 预览变更后 nemoclaw apply 应用部署。支持将 agent 沙箱作为 pod 运行在 Kubernetes/OpenShift，托管文件持久化到挂载存储，并提供 CLI 与 Rust SDK。支持托管 vLLM、Ollama、llama.cpp 推理服务或托管端点。Windows ARM64 无原生包，需从 WSL2 源码构建。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 1,185 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 平台:WINDOWS / LINUX · 协议:—

## 能力要点

- YAML desired-state 工作流：plan 预览、apply 应用部署变更
- 在 NVIDIA OpenShell 沙箱中运行 OpenClaw 或 Hermes agent
- 支持托管 vLLM/Ollama/llama.cpp 推理或托管端点
- 可将 agent 沙箱部署为 Kubernetes/OpenShift pod

## 适用场景

- 为 agent 沙箱声明网络策略并集中路由 API 凭据
- 在自有 K8s 集群上以 pod 形式部署多个隔离 agent
- 编辑同一 YAML 修改端口等设置后原地更新运行中的沙箱

## 场景标签

 · 领域:LLM 基础设施/agent 运行管理

## 证据(README 行号)

> L9: Configure and deploy sandboxed AI agents from a YAML file.
> L33: |Run sandboxed agents|Deploy OpenClaw or Hermes in an NVIDIA OpenShell sandbox and connect through its native inter
> L34: |Connect models|Use hosted endpoints or run managed vLLM, Ollama, or llama.cpp services, as inference configuration

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NemoClaw 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 22800 --> 23196
    line [22833, 22984, 23003, 23012, 23018, 23025, 23029, 23042, 23049, 23050, 23054, 23058, 23063, 23069, 23079, 23097, 23108, 23110, 23112, 23121, 23137, 23143, 23150, 23156, 23163, 23163]
```

2026-11-07 22,833 → 2026-12-08 23,163（+330）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2fc8e12dd904` · [字段定义](../../DATASET.md)*
