# octelium/cordium

⭐ 113 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/octelium/cordium) · [官网](https://octelium.com/docs/cordium) · 组织维护

**面向开发者与 AI agent 的身份驱动沙箱执行与无凭证基础设施访问平台**

基于 Kubernetes 与 Octelium 构建的自托管沙箱平台，服务人类用户与 AI agent。核心由两部分组成：在 rootless 容器沙箱中运行长时工作负载（远程开发环境、持久编码会话、服务器）与短时任务（agent 运行、CI/CD、脚本），可通过浏览器、SSH、CLI 或 gRPC SDK 访问；以及借助 Octelium ZTNA 提供基于身份的无凭证基础设施访问，上游凭证不进入沙箱。支持 YAML 声明式环境、快照与共享卷、出口网络管控、OpenTelemetry 审计，并内置可在专用沙箱中运行的 Agent 助手。按 Apache 2.0 单租户自托管设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- rootless 容器沙箱支持持久、临时与可分叉存储（快照回滚/并行运行）
- 基于身份的无凭证访问：psql/ssh/curl/kubectl 等标准工具无需持有上游凭证
- 内置 Cordium Agent 助手，可在沙箱内以用户身份创建/管理 Workspace
- 提供 Go/Python/Rust/TypeScript 官方 gRPC SDK，支持 OIDC/SAML/passkeys 认证

## 适用场景

- 为 AI agent 提供隔离可复现的执行环境并控制出口流量
- 远程开发环境：浏览器/SSH/IDE 接入持久编码会话
- 让 agent 与 CI 流水线无凭证访问数据库、SSH、内部 API 与 LLM 服务
- 用快照实现环境回滚或并行运行多个变体

## 场景标签

 · 领域:开发者基础设施/沙箱与安全访问

## 证据(README 行号)

> L9: Cordium is a free and open source, self-hosted, identity-based, horizontally scalable sandbox platform built on Kube
> L13: - **General-purpose sandboxed execution**: a platform for running both long-lived workloads (remote development env
> L37: - **A built-in AI assistant.** Chat with the Cordium Agent which runs in a dedicated sandbox from the web portal to

## 星数曲线

```mermaid
xychart-beta
    title "octelium/cordium 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 86 --> 115
    line [88, 89, 90, 91, 92, 93, 94, 97, 99, 104, 107, 108, 110, 111, 112, 113, 113]
```

2026-11-24 88 → 2026-12-23 113（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `07d6bbc5f2ef` · [字段定义](../../DATASET.md)*
