# kubestellar/console

⭐ 158 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/kubestellar/console) · [官网](https://console.kubestellar.io) · 组织维护

**AI 驱动的多集群 Kubernetes 管理仪表盘**

KubeStellar Console 是一个面向多集群 Kubernetes 运维的仪表盘，带 250+ CNCF 项目的引导式安装任务（missions）。支持托管演示（内置演示数据、无需安装）、本地自托管（start.sh 下载预构建二进制）与 deploy.sh 部署进集群。通过本地 kc-agent 守护进程桥接浏览器与 kubeconfig 上下文及 AI 提供方；AI 功能需自托管并配置自己的 key。扩展支持 console-marketplace 社区仪表盘/卡片/主题。GitHub OAuth 登录与 PAT 驱动的社区组件均为可选配置。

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

- 带 250+ CNCF 项目的引导式安装任务
- start.sh 一条命令下载预构建 console 与 kc-agent 二进制
- kc-agent 桥接本地 kubeconfig 上下文与 AI 提供方（HTTP/WS，支持 Bearer token 认证）
- console-marketplace 提供社区仪表盘、卡片预设与主题

## 适用场景

- 无集群环境下通过托管演示探索 UI 与 missions
- 自托管后连接自己的多个 kubeconfig 集群统一管理
- 部署进集群并配置 GitHub OAuth 团队登录
- 通过市场扩展 AI/ML、安全、GitOps 等运维面板

## 场景标签

 · 领域:云原生/Kubernetes 运维

## 证据(README 行号)

> L9: AI-powered multi-cluster Kubernetes dashboard with guided install missions for 250+ CNCF projects.
> L21: The hosted demo is a self-contained showcase: it serves canned demo data and intentionally **does not** talk to a l
> L62: `kc-agent` is a small local HTTP/WS daemon that the **self-hosted** console talks to (default `http://127.0.0.1:858

## 星数曲线

```mermaid
xychart-beta
    title "kubestellar/console 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-12", "2026-12-18"]
    y-axis "stars" 155 --> 159
    line [156, 158, 157, 158]
```

2026-12-05 156 → 2026-12-18 158（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e9f98a8714d7` · [字段定义](../../DATASET.md)*
