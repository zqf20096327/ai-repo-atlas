# kubestellar/console

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/kubestellar/console) · [官网](https://console.kubestellar.io) · 组织维护

**给运维者的 AI 多集群 Kubernetes 仪表盘，含 250+ CNCF 项目安装引导**

KubeStellar Console 是一个多集群 Kubernetes 管理仪表盘，提供托管演示站点（内置演示数据、不连接本地集群）与自托管两种使用路径。自托管时由本地守护进程 kc-agent 桥接浏览器请求到本机 kubeconfig 上下文与 AI 提供商，AI 功能需自备密钥；无需 AI 时仅浏览 UI 可不装 kc-agent。支持 start.sh 一键下载预编译二进制、deploy.sh 部署进集群（含 OpenShift/Ingress/GitHub OAuth 选项）、GitHub OAuth 登录与 PAT 驱动的社区活动组件，并通过 console-marketplace 仓库扩展仪表盘内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 托管演示站 console.kubestellar.io 免安装浏览，内置演示数据
- kc-agent 本地守护进程桥接 kubeconfig 上下文与 AI 提供商
- 为 250+ CNCF 项目提供引导式安装任务
- console-marketplace 社区市场提供仪表盘、卡片预设与主题

## 适用场景

- 在一个界面查看和操作多个 Kubernetes 集群
- 按引导任务安装 CNCF 生态项目
- 自托管后接入自己的 AI 密钥操作自有集群
- 通过市场分享或复用社区仪表盘内容

## 场景标签

 · 领域:云原生/Kubernetes 运维工具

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `088dbbb54f25` · [字段定义](../../DATASET.md)*
