# wellCh4n/oops

⭐ 18 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/wellCh4n/oops) · 个人维护 · 中文 README

**供人与 AI Agent 共同操作的 Kubernetes 运维 PaaS**

一个 Kubernetes PaaS 平台，将人类与 AI Agent 作为同等的一等操作者：支持从 Git、ZIP 包或预构建镜像部署应用，管理多集群与节点调度，流式查看构建与 Pod 日志，配置域名与 TLS，并提供沙箱工作区与回滚。人通过 Web UI 操作，Agent 通过内置无状态 MCP 服务器、OpenAPI REST API 及自更新的 CLI Skill 驱动同一平台，共享个人访问令牌与权限。部署依赖 Kubernetes 1.22+ 集群与 MySQL 8.x，提供 Docker Compose 与源码运行两种方式。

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

- 内置无状态 Streamable HTTP MCP 服务器（/mcp）供 AI 客户端接入
- 支持 Git / ZIP / 预构建镜像三种部署来源及一键回滚
- 多集群管理与跨命名空间应用迁移
- 沙箱 K8s 工作区与浏览器终端

## 适用场景

- 为内部开发平台补充 Agent 可编程操作面
- 通过 Claude、Cursor 等 MCP 客户端用自然语言执行部署与运维
- 在无 GitOps 流程下从 ZIP 或镜像直接部署应用
- 集中管理多个 Kubernetes 集群的域名、日志与告警

## 场景标签

 · 领域:云原生/DevOps 平台

## 证据(README 行号)

> L6: OOPS is a Kubernetes PaaS where **humans and AI Agents are equal first-class operators**. Deploy applications, manag
> L31: |**Agent Automation**|Built-in stateless MCP server (`/mcp`), `/openapi/**` REST API, and self-updating CLI Skill s
> L37: ## Connect AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "wellCh4n/oops 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 20
    line [15, 16, 15, 16, 17, 19, 19]
```

2026-12-03 15 → 2027-01-02 19（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b504c8e6a306` · [字段定义](../../DATASET.md)*
