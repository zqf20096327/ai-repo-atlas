# qdrant/qcloud-cli

⭐ 22 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/qdrant/qcloud-cli) · 组织维护

**面向 Qdrant Cloud 用户的集群管理命令行工具**

qdrant 官方的 Qdrant Cloud 命令行接口，通过终端管理集群的创建、扩缩容、备份、IAM、推理资源与混合云环境，覆盖云 API 的可用能力。提供 OAuth 登录、命名上下文切换多账户、配置文件与环境变量三级配置，支持 --json 机器可读输出。安装方式包括 Homebrew、安装脚本、GitHub Releases 二进制与 go install 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理集群、备份、IAM、推理资源与混合云环境的命令组
- OAuth 登录与命名上下文，多账户切换
- 配置文件、环境变量与 --config 三级配置优先级
- 提供 Homebrew、安装脚本、Release 二进制与 go install 四种安装途径

## 适用场景

- 在终端中创建、扩缩容和删除 Qdrant Cloud 集群
- 为 CI 流水线配置 API key 自动化操作云资源
- 在多个 Qdrant Cloud 账户与环境之间切换上下文

## 场景标签

 · 领域:云基础设施/数据库运维工具

## 证据(README 行号)

> L5:  The official command-line interface for managing Qdrant Cloud
> L7: `qcloud` is the CLI for Qdrant Cloud. It lets you manage clusters, authentication and anything the API has to offer 
> L66: |`qcloud cluster`|Clusters: create, describe, list, scale, update, restart, suspend, delete, logs, alerts, API keys

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/qcloud-cli 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-27 22 → 2026-12-26 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e719cc5a072` · [字段定义](../../DATASET.md)*
