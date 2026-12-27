# kubestellar/console

⭐ 163 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/kubestellar/console) · [官网](https://console.kubestellar.io) · 组织维护

**AI 多集群 Kubernetes 仪表盘，含 250+ CNCF 项目引导安装任务**

面向多集群 Kubernetes 的 Web 仪表盘：提供引导式安装任务（覆盖 250+ 个 CNCF 项目）、集群切换、可扩展的社区内容市场（仪表盘卡片、预设与主题）。托管版无需安装即可用内置演示数据浏览 UI；自托管时通过 start.sh 下载预编译的 console 与 kc-agent 二进制运行，kc-agent 作为本地 HTTP/WS 守护进程，将浏览器请求转发到 kubeconfig 上下文和 AI 提供商，AI 功能需自托管并配置自己的密钥。支持 GitHub OAuth 登录与 PAT 配置。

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

- 引导式安装任务覆盖 250+ 个 CNCF 项目
- kc-agent 本地守护进程桥接浏览器与 kubeconfig 集群及 AI 提供商
- 托管演示站无需安装与集群即可浏览 UI
- 市场可扩展仪表盘卡片、预设与主题

## 适用场景

- 在一个界面管理多个 Kubernetes 集群
- 按引导任务安装 CNCF 生态项目
- 不用本地环境直接在线体验仪表盘功能

## 场景标签

 · 领域:云原生/Kubernetes 管理工具

## 证据(README 行号)

> L9: AI-powered multi-cluster Kubernetes dashboard with guided install missions for 250+ CNCF projects.
> L21: The hosted demo is a self-contained showcase: it serves canned demo data and intentionally **does not** talk to a l
> L62: `kc-agent` is a small local HTTP/WS daemon that the **self-hosted** console talks to (default `http://127.0.0.1:858

## 星数曲线

```mermaid
xychart-beta
    title "kubestellar/console 星数(近 10 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 155 --> 164
    line [156, 158, 157, 158, 159, 160, 161, 162, 163, 163]
```

2026-12-05 156 → 2026-12-27 163（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `85f9f31f6000` · [字段定义](../../DATASET.md)*
