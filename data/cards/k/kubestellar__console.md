# kubestellar/console

⭐ 157 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/kubestellar/console) · [官网](https://console.kubestellar.io) · 组织维护

**Kubernetes 多集群管理控制台，为开发者提供引导式安装任务与 AI 辅助**

面向 Kubernetes 运维的 AI 多集群 dashboard，内置覆盖 250+ CNCF 项目的引导式安装任务（missions）。提供托管演示版（无需安装）与自托管两种方式：自托管通过 start.sh 下载预构建二进制运行，或用 deploy.sh 部署到集群；kc-agent 作为本地 HTTP/WS 守护进程桥接浏览器与 kubeconfig 上下文及 AI 提供商。AI 功能（自适应卡片建议、任务帮助）为可选项，需自托管并配置自带密钥（BYOK）。支持 GitHub OAuth 登录与 Marketplace 社区扩展。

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

- 覆盖 250+ CNCF 项目的引导式安装任务
- kc-agent 本地守护进程桥接 kubeconfig 上下文与 AI 提供商
- 提供托管演示版，无需集群与安装即可浏览
- Marketplace 提供社区 dashboard、卡片预设与主题

## 适用场景

- 在一个控制台查看和操作多个 Kubernetes 集群
- 按引导任务安装 CNCF 项目
- 自托管后用自带 API key 获得 AI 卡片建议与任务帮助

## 场景标签

 · 领域:云原生/Kubernetes 运维

## 证据(README 行号)

> L9: AI-powered multi-cluster Kubernetes dashboard with guided install missions for 250+ CNCF projects.
> L211: The console can use AI for adaptive card suggestions and mission help. AI is **optional** — the UI, missions, and 
> L213: **Important**: AI BYOK only works on the **self-hosted** console. The hosted demo at console.kubestellar.io explic

## 星数曲线

```mermaid
xychart-beta
    title "kubestellar/console 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-12", "2026-12-16"]
    y-axis "stars" 155 --> 159
    line [156, 158, 157, 157]
```

2026-12-05 156 → 2026-12-16 157（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b677d27e2ec1` · [字段定义](../../DATASET.md)*
