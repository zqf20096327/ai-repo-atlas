# NVIDIA/NemoClaw

⭐ 23,320 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/NVIDIA/NemoClaw) · [官网](https://docs.nvidia.com/nemoclaw/latest/) · 组织维护

**在 NVIDIA OpenShell 沙箱中安全运行 AI agent 的部署工具**

NemoClaw 提供以 YAML 声明式配置与部署沙箱化 AI agent 的 CLI 与 Rust SDK：选择 agent（OpenClaw/Hermes）、模型、工具与网络策略，通过 nemoclaw plan/apply 预览并应用部署变更，支持文件持久化与挂载存储。推理可接托管端点或本地 vLLM/Ollama/llama.cpp 服务，也可将 agent 沙箱以 pod 形式部署到 Kubernetes/OpenShift。要求 v0.1.2+ CLI，Windows 需经 WSL2 运行。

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

- YAML 声明式 agent 部署：plan 预览、apply 应用、变更可审查
- 运行于 NVIDIA OpenShell 沙箱，支持网络策略与凭据路由
- 支持 Docker/Podman 镜像与 Kubernetes/OpenShift pod 部署
- 提供 Rust SDK 与社区用例配方库

## 适用场景

- 以声明式配置批量部署和管理沙箱化 agent
- 将 agent 沙箱部署到现有 Kubernetes/OpenShift 集群
- 为 agent 接入托管或本地模型推理服务
- 在同一 YAML 中编排多个独立沙箱的 agent

## 场景标签

 · 领域:AI agent 基础设施/部署运维

## 证据(README 行号)

> L10: Configure and deploy sandboxed AI agents from a YAML file.
> L36: |Run sandboxed agents|Deploy OpenClaw or Hermes in an NVIDIA OpenShell sandbox and connect through its native inter
> L37: |Connect models|Use hosted endpoints or run managed vLLM, Ollama, or llama.cpp services, as inference configuration

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NemoClaw 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 23092 --> 23340
    line [23112, 23121, 23137, 23143, 23150, 23156, 23163, 23165, 23182, 23191, 23192, 23202, 23206, 23208, 23215, 23229, 23232, 23238, 23244, 23260, 23278, 23292, 23299, 23308, 23310, 23320, 23320]
```

2026-11-30 23,112 → 2026-12-29 23,320（+208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `57f25e06a614` · [字段定义](../../DATASET.md)*
