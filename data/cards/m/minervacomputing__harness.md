# minervacomputing/harness

⭐ 18 · TypeScript · MIT · 推送 2026-10-27 · [GitHub](https://github.com/minervacomputing/harness) · [官网](https://minervacomputing.com) · 个人维护

**面向敏感数据与业务应用的受治理 AI agent 引擎**

Minerva 的开源引擎部分：在 Cloudflare 上运行每个 agent 回合，包含沙箱、权限检查与连接器。核心机制是 agent 不持有任何凭证——命令在无密钥、无网络的密封 microVM 中执行，每次工具调用经网关按资源级权限检查（20 个连接器，覆盖 Gmail、Slack、Stripe、GitHub 等）。文件任务由对话专属 microVM 中的 shell 与 Python 处理。仅含引擎；托管产品端为私有 Laravel 应用，不支持自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 不持凭证：microVM 无密钥无网络，凭证加密存储
- 每次调用经资源级权限检查，deny 优先
- 20 个连接器，按文件夹/标签/频道/金额等粒度授权
- 对抗 prompt injection：权限拦截与无密钥环境

## 适用场景

- 让客服 agent 在 Stripe 中执行限额内退款并回邮件
- 企业内部让 agent 读取/操作 Gmail、Slack、Notion 等但受细粒度权限约束
- 研究受治理 agent 的信任模型与架构设计

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: This repository is **Minerva's open harness**: the engine that runs each agent turn, with its sandbox, its permissi
> L22: - **Every call is checked.** Each action goes through Minerva's permission check, against the permissions you set, 

## 星数曲线

```mermaid
xychart-beta
    title "minervacomputing/harness 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `c84921b684ec` · [字段定义](../../DATASET.md)*
