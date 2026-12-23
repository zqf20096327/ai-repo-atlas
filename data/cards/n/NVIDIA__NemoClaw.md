# NVIDIA/NemoClaw

⭐ 23,278 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA/NemoClaw) · [官网](https://docs.nvidia.com/nemoclaw/latest/) · 组织维护

**在 NVIDIA OpenShell 沙箱中安全管理 agent 部署与推理**

NemoClaw Agent Configs 用一份 YAML 声明式描述 agent 部署：选择 agent（OpenClaw/Hermes）、模型、工具与网络策略，通过 nemoclaw plan 预览、apply 应用变更。部署在 NVIDIA OpenShell 沙箱内运行，接入托管端点或托管 vLLM/Ollama/llama.cpp 推理服务，支持加载技能目录与 MCP 服务器、API 凭据经 OpenShell 路由、挂载存储持久化文件，并可部署为 Kubernetes/OpenShift pod。提供 CLI 与 Rust SDK，附 Linux 与 Apple silicon macOS 一键安装器；Windows ARM64 需在 WSL2 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 1,185 位贡献者
- 涨星:近 1 天 **+5**(自 20261016 起算)
- 平台:WINDOWS / LINUX · 协议:—

## 能力要点

- YAML 声明式配置，plan/apply 预览并应用部署变更
- 在 OpenShell 沙箱中运行 OpenClaw/Hermes 并声明网络策略
- 支持托管 vLLM/Ollama/llama.cpp 或托管端点作为推理后端
- 可部署为 Kubernetes/OpenShift pod，提供 CLI 与 Rust SDK

## 适用场景

- 在隔离沙箱中以受控网络策略运行 agent
- 用一份 YAML 统一管理多个 agent 的部署与模型选择
- 在现有 K8s 集群上以 pod 方式部署 agent 沙箱

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: Configure and deploy sandboxed AI agents from a YAML file.
> L36: |Connect models|Use hosted endpoints or run managed vLLM, Ollama, or llama.cpp services, as inference configuration
> L53: |Deploy agents as pods on Kubernetes or OpenShift|Run each agent's sandbox as a pod on an existing cluster, using t

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NemoClaw 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 23049 --> 23298
    line [23069, 23079, 23097, 23108, 23110, 23112, 23121, 23137, 23143, 23150, 23156, 23163, 23165, 23182, 23191, 23192, 23202, 23206, 23208, 23215, 23229, 23232, 23238, 23244, 23260, 23278]
```

2026-11-24 23,069 → 2026-12-23 23,278（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e0beba17b84f` · [字段定义](../../DATASET.md)*
