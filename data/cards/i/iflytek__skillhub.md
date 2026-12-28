# iflytek/skillhub

⭐ 5,620 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/iflytek/skillhub) · [官网](https://skill.xfyun.cn) · 组织维护 · 中文 README

**企业自托管的 agent 技能包注册中心，支持发布、版本与治理**

自托管的开源 agent 技能注册平台：团队可发布技能包、语义化版本管理（beta/stable/latest 标签）、通过全文搜索发现技能、CLI 安装。治理机制包括 RBAC（Owner/Admin/Member 角色）、命名空间可见性规则、审核流程与审计日志。面向需在企业防火墙内私有部署的组织，支持 Docker Compose 与 Kubernetes 部署，可插拔存储（本地文件系统/S3/MinIO），提供 REST API 及 ClawHub 风格客户端兼容层。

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

- 技能包发布与语义化版本管理，自动 latest 跟踪
- RBAC 与审计日志的治理机制，命名空间级审核与全局晋级管控
- 支持 Docker Compose / Kubernetes 自托管部署，数据主权保留在内部
- 原生 REST API 与 ClawHub 风格注册表客户端兼容层

## 适用场景

- 企业内部私有共享 agent 技能包并管控发布流程
- 在防火墙内部署技能注册中心以满足合规要求
- 通过 CLI 与 REST API 集成技能分发到 agent 工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  An enterprise-grade, open-source agent skill registry — publish, discover, and manage reusable skill packages acros
> L24: SkillHub is a self-hosted platform that gives teams a private,
> L91: - **CLI-First** — Native REST API plus a compatibility layer for

## 星数曲线

```mermaid
xychart-beta
    title "iflytek/skillhub 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 5493 --> 5631
    line [5505, 5504, 5514, 5517, 5524, 5530, 5536, 5535, 5543, 5563, 5569, 5560, 5564, 5568, 5572, 5581, 5582, 5585, 5598, 5606, 5611, 5613, 5614, 5617, 5620]
```

2026-11-29 5,505 → 2026-12-28 5,620（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f26d9e78e4fd` · [字段定义](../../DATASET.md)*
