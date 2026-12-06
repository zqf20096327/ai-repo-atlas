# kubestellar/console

⭐ 156 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/kubestellar/console) · [官网](https://console.kubestellar.io) · 组织维护

**多集群 Kubernetes 管理仪表盘，带可选 AI 辅助**

面向多集群 Kubernetes 运维的 Web 仪表盘，提供 250+ CNCF 项目的引导式安装任务（missions）、集群管理与可观测性卡片。可通过 console-marketplace 扩展社区仪表盘、卡片预设与主题。本地自托管时由 kc-agent（本地 HTTP/WS 守护进程）桥接 kubeconfig 上下文与 AI 提供商；AI 用于自适应卡片建议与任务帮助，为可选功能（BYOK，仅自托管可用），未配置 AI 密钥时 UI、missions 与仪表盘照常工作。支持托管演示（内置演示数据）、start.sh 预编译二进制安装、deploy.sh 部署进集群及 GitHub OAuth 登录。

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

- 250+ CNCF 项目的引导式安装任务
- kc-agent 桥接本地 kubeconfig 上下文与 AI 提供商
- console-marketplace 社区仪表盘/卡片/主题扩展
- 无需安装的托管演示环境（console.kubestellar.io）

## 适用场景

- 在单一界面查看和操作多个 Kubernetes 集群
- 按引导任务安装 CNCF 生态项目
- 为 Kubernetes 运维仪表盘添加 AI 卡片建议
- 以社区主题与卡片预设定制运维看板

## 场景标签

 · 领域:云原生/Kubernetes 运维

## 证据(README 行号)

> L9: AI-powered multi-cluster Kubernetes dashboard with guided install missions for 250+ CNCF projects.
> L211: The console can use AI for adaptive card suggestions and mission help. AI is **optional** — the UI, missions, and 
> L213: **Important**: AI BYOK only works on the **self-hosted** console. The hosted demo at console.kubestellar.io explic

## 星数曲线

```mermaid
xychart-beta
    title "kubestellar/console 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 155 --> 157
    line [156, 156]
```

2026-12-05 156 → 2026-12-06 156（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4f476409f0b7` · [字段定义](../../DATASET.md)*
