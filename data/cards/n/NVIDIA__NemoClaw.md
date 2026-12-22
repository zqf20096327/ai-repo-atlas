# NVIDIA/NemoClaw

⭐ 23,260 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/NVIDIA/NemoClaw) · [官网](https://docs.nvidia.com/nemoclaw/latest/) · 组织维护

**在 NVIDIA OpenShell 沙箱中配置和部署 AI agent 的工具**

NemoClaw 通过 YAML 格式的 Agent Configs 描述 agent 部署：选择 agent（OpenClaw/Hermes）、模型、工具与网络访问策略，经 nemoclaw plan 预览、apply 应用，运行在 NVIDIA OpenShell 沙箱内并可部署为 Kubernetes/OpenShift pod。模型接入支持托管端点或托管 vLLM/Ollama/llama.cpp 服务。提供 CLI、Rust SDK、Linux 与 Apple silicon macOS 一键安装包，Windows ARM64 需在 WSL2 从源码构建。支持技能文件夹加载、MCP 服务器连接、挂载存储持久化文件。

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

- YAML 声明式部署：plan 预览变更后 apply 应用
- agent 运行于 NVIDIA OpenShell 沙箱，含网络策略与凭据路由
- 支持托管 vLLM、Ollama、llama.cpp 推理服务或托管端点
- 可部署为 Kubernetes/OpenShift pod，提供 Rust SDK 与社区 recipes

## 适用场景

- 在沙箱环境中更安全地运行 OpenClaw/Hermes 等 agent
- 用统一 YAML 管理多个 agent 的部署与网络策略
- 在企业 Kubernetes/OpenShift 集群上以 pod 形式运行 agent

## 场景标签

 · 领域:LLM 基础设施/agent 运行管理

## 证据(README 行号)

> L10: Configure and deploy sandboxed AI agents from a YAML file.
> L35: |Run sandboxed agents|Deploy OpenClaw or Hermes in an NVIDIA OpenShell sandbox and connect through its native inter
> L36: |Connect models|Use hosted endpoints or run managed vLLM, Ollama, or llama.cpp services, as inference configuration

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/NemoClaw 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 23050 --> 23279
    line [23069, 23079, 23097, 23108, 23110, 23112, 23121, 23137, 23143, 23150, 23156, 23163, 23165, 23182, 23191, 23192, 23202, 23206, 23208, 23215, 23229, 23232, 23238, 23244, 23260]
```

2026-11-23 23,069 → 2026-12-22 23,260（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b31f23d50039` · [字段定义](../../DATASET.md)*
