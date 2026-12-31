# WagnerAgent/awesome-mcp-servers-devops

⭐ 102 · CC0-1.0 · 推送 2026-12-30 · [GitHub](https://github.com/WagnerAgent/awesome-mcp-servers-devops) · [官网](https://trywagner.dev) · 个人维护

**面向 DevOps 工作流的 MCP 服务器分类清单**

按 DevOps 场景组织的 Model Context Protocol 服务器聚合清单，覆盖源码托管、基础设施即代码（Terraform/Vault/Pulumi 等）、Kubernetes 与容器、命令行与本地运维、浏览器自动化等类别；每类区分官方实现（GitHub/GitLab/HashiCorp/Docker 等官方维护）与社区选项，部分条目标注安全特性（lockdown 模式、只读模式、secrets 掩码）与版本要求。为需要为 AI agent 接入 DevOps 工具链的用户提供选型索引，本身不提供可安装的服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按源码托管/IaC/K8s/CI-CD/可观测/安全等类别组织条目
- 区分官方实现与社区选项，标注维护者身份
- 标注安全相关特性：防提示注入 lockdown 模式、只读模式、非破坏模式

## 适用场景

- 为 AI agent 选型接入 GitHub/Kubernetes/Terraform 的 MCP 服务器
- 查找 DevOps 各环节官方或社区维护的 MCP 集成
- 评估各 MCP 服务器的安全防护特性

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # Awesome MCP Servers for DevOps Awesome
> L3: > A curated list of Model Context Protocol servers for DevOps workflows — infrastructure, CI/CD, monitoring, securit

## 星数曲线

```mermaid
xychart-beta
    title "WagnerAgent/awesome-mcp-servers-devops 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-20", "2026-12-27", "2026-12-31"]
    y-axis "stars" 99 --> 104
    line [100, 102, 103, 102, 102]
```

2026-12-02 100 → 2026-12-31 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4f6ba8e3fba9` · [字段定义](../../DATASET.md)*
