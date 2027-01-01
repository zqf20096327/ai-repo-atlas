# kubestellar/console

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kubestellar/console) · [官网](https://console.kubestellar.io) · 组织维护

**面向多集群运维者的 Kubernetes 仪表盘，带 AI 功能**

KubeStellar Console 是一个多集群 Kubernetes 仪表盘，提供面向 250+ CNCF 项目的引导式安装任务（missions）、仪表盘卡片、主题与可观测性内容。通过本地 kc-agent 守护进程把浏览器请求转发到 kubeconfig 上下文和 AI 提供商。支持托管演示版（内置演示数据，不连接本地 agent）、本地自托管（start.sh 下载预构建二进制）、集群内部署（deploy.sh/Helm）。市场（marketplace）提供社区仪表盘、卡片预设与主题。支持 macOS/Linux/Windows（含 WSL2），可选 GitHub OAuth 登录与 PAT 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向 250+ CNCF 项目的引导式安装任务
- kc-agent 桥接自托管控制台与 kubeconfig 上下文及 AI 提供商
- console-marketplace 提供社区仪表盘、卡片预设与主题
- 托管演示版无需安装即可试用，start.sh 一条命令本地安装

## 适用场景

- 在单一仪表盘中查看和管理多个 Kubernetes 集群
- 按引导任务安装和学习 CNCF 项目
- 通过市场扩展 AI/ML、安全、GitOps 等运维面板
- 使用自己的 API key 在自托管环境启用 AI 功能

## 场景标签

 · 领域:云原生/Kubernetes 运维

## 证据(README 行号)

> L9: AI-powered multi-cluster Kubernetes dashboard with guided install missions for 250+ CNCF projects.
> L21: The hosted demo is a self-contained showcase: it serves canned demo data and intentionally **does not** talk to a l
> L62: `kc-agent` is a small local HTTP/WS daemon that the **self-hosted** console talks to (default `http://127.0.0.1:858

## 星数曲线

```mermaid
xychart-beta
    title "kubestellar/console 星数(近 12 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 155 --> 165
    line [156, 158, 157, 158, 159, 160, 161, 162, 163, 164, 163, 163]
```

2026-12-05 156 → 2027-01-01 163（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `71e414c4120d` · [字段定义](../../DATASET.md)*
