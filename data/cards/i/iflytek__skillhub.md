# iflytek/skillhub

⭐ 5,560 · Java · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/iflytek/skillhub) · [官网](https://skill.xfyun.cn) · 组织维护 · 中文 README

**企业自托管 agent 技能注册表：发布、检索、治理技能包**

SkillHub 是一个可自托管的 agent 技能包注册表平台，团队可发布带语义化版本与标签的技能包，成员通过全文检索发现并通过 CLI 安装。治理机制包括命名空间（Owner/Admin/Member 角色）、RBAC 可见性规则、团队与全局两级审核，治理操作写入审计日志。存储可插拔（本地文件系统 / S3 / MinIO），提供 REST API 与兼容 ClawHub 风格客户端的协议层，通过 Docker 或 Kubernetes 在防火墙内部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能包发布与语义化版本管理（beta/stable 标签、latest 自动跟踪）
- 命名空间级 RBAC 与两级审核，治理操作审计日志
- CLI 优先：REST API 外加 ClawHub 风格注册表客户端兼容层
- 可插拔存储：本地文件系统开发、S3/MinIO 生产

## 适用场景

- 在防火墙内部署私有技能注册表共享团队 agent 技能
- 按命名空间给团队分配发布与审核权限
- 通过 CLI 检索并安装组织内可复用的技能包

## 场景标签

 · 领域:AI 基础设施/agent 技能管理

## 证据(README 行号)

> L3:  An enterprise-grade, open-source agent skill registry — publish, discover, and manage reusable skill packages acros
> L24: SkillHub is a self-hosted platform that gives teams a private,
> L91: - **CLI-First** — Native REST API plus a compatibility layer for

## 星数曲线

```mermaid
xychart-beta
    title "iflytek/skillhub 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5403 --> 5584
    line [5418, 5422, 5428, 5433, 5437, 5442, 5422, 5430, 5440, 5465, 5481, 5499, 5503, 5505, 5504, 5514, 5517, 5524, 5530, 5536, 5535, 5543, 5563, 5569]
```

2026-11-13 5,418 → 2026-12-12 5,569（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `06e968849afd` · [字段定义](../../DATASET.md)*
