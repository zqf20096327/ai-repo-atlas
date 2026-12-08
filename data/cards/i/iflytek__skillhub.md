# iflytek/skillhub

⭐ 5,543 · Java · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/iflytek/skillhub) · [官网](https://skill.xfyun.cn) · 组织维护 · 中文 README

**企业自托管的 agent 技能注册中心：发布、发现与治理技能包**

自托管平台，为团队提供私有、受治理的 agent 技能共享环境：上传带语义化版本与标签的技能包，推送至命名空间，其他成员通过全文搜索发现或经 CLI 安装。治理机制包括命名空间级 RBAC（Owner/Admin/Member）、平台管理员对全局范围的晋升门控、审计日志记录治理操作。支持防火墙后的本地部署，存储可插拔（本地文件系统/S3/MinIO），提供 REST API 与兼容 ClawHub 风格客户端的协议层。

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

- 技能包语义化版本管理与 latest 自动跟踪
- 命名空间级 RBAC 与晋升门控，治理操作记入审计日志
- 全文搜索，按命名空间、下载量、评分过滤，含可见性规则
- CLI 优先：原生 REST API 外加 ClawHub 风格客户端兼容层

## 适用场景

- 企业内部自建私有 agent 技能注册中心
- 按团队命名空间管理技能的发布与审批
- 在防火墙内部署并保留数据主权

## 场景标签

 · 领域:AI 基础设施/技能注册中心

## 证据(README 行号)

> L3:  An enterprise-grade, open-source agent skill registry — publish, discover, and manage reusable skill packages acros
> L24: SkillHub is a self-hosted platform that gives teams a private,
> L91: - **CLI-First** — Native REST API plus a compatibility layer for

## 星数曲线

```mermaid
xychart-beta
    title "iflytek/skillhub 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 5353 --> 5552
    line [5369, 5389, 5400, 5410, 5418, 5422, 5428, 5433, 5437, 5442, 5422, 5430, 5440, 5465, 5481, 5499, 5503, 5505, 5504, 5514, 5517, 5524, 5530, 5536, 5535, 5535]
```

2026-11-08 5,369 → 2026-12-08 5,535（+166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a3afdd0ebfd7` · [字段定义](../../DATASET.md)*
