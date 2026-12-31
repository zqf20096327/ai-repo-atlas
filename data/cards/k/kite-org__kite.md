# kite-org/kite

⭐ 3,278 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kite-org/kite) · [官网](https://kitehq.dev/) · 组织维护 · 中文 README

**多集群 Kubernetes 管理工作台，含 AI 辅助排障**

Kite 是一个开源的多集群 Kubernetes 管理平台，覆盖可观测性（Prometheus 集成、实时日志）、运维（CRD/Helm 发布管理、YAML 编辑、浏览器终端）、集群接入（kubeconfig/云托管认证/隧道 Agent）与权限治理（OAuth/OIDC/LDAP、RBAC、用户模拟、审计日志）。AI 部分包括内置 AI Workspace 排障与内置 MCP 服务器，可接入 Claude Code、Cursor 等外部 agent，操作受当前用户 RBAC 约束。提供桌面端安装包、Helm、Docker、Manifest 与源码构建多种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多集群统一工作台：Prometheus 监控、实时日志、Helm 发布管理与回滚
- 内置 AI Workspace 排障，human-in-the-loop YAML diff 确认且受 RBAC 约束
- 内置 /mcp 服务器，供外部编码 agent 通过 RBAC 范围 API key 接入
- 插件体系：Argo CD、Flux CD、Istio 等官方插件及 React 插件 SDK

## 适用场景

- 在单一工作台管理多个 Kubernetes 集群的资源与 Helm 发布
- 运维人员按 RBAC 权限通过 AI 辅助排查集群故障
- 通过隧道 Agent 接入私有/边缘/NAT 后的集群
- 搭建带审计日志与用户模拟的共享集群控制台

## 场景标签

 · 领域:云原生/Kubernetes 运维

## 证据(README 行号)

> L7: Kite is a lightweight, open-source Kubernetes workspace for multi-cluster operations, observability, access control,
> L44: ### AI Workspace & Built-in MCP
> L46: - Investigate incidents in the built-in **AI Workspace** with Prometheus charts, Pod logs, and human-in-the-loop YA

## 星数曲线

```mermaid
xychart-beta
    title "kite-org/kite 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-31"]
    y-axis "stars" 3248 --> 3280
    line [3252, 3250, 3252, 3255, 3257, 3256, 3257, 3256, 3257, 3258, 3259, 3265, 3267, 3272, 3275, 3274, 3278]
```

2026-12-01 3,252 → 2026-12-31 3,278（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3c21613cf54f` · [字段定义](../../DATASET.md)*
