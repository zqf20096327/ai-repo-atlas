# instancez/instancez

⭐ 70 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/instancez/instancez) · [官网](https://instancez.ai) · 组织维护

**单二进制的 Supabase 开源替代后端，YAML 定义 schema**

面向开发者的 Postgres 后端即服务：以单个 YAML 文件声明表、RLS、存储、RPC 与函数，自动对线上数据库做增量迁移；兼容 supabase-js 等现有客户端，提供 auth、REST、RPC、storage、functions 与 Realtime。单二进制可本地、Docker、Kubernetes、AWS Lambda 或自有 VM 运行，也可托管到官方云。YAML 模式设计为可被 LLM 整体读取，另附带 SKILL.md 供编码 Agent 学习语法与 CLI。限制：不支持电话/SMS 登录，存储仅支持 JPEG/PNG。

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

- 一个 YAML 文件即 schema，自动 diff 生成增量迁移
- 兼容 Supabase 客户端：auth、REST、RPC、storage、Realtime
- 单个自包含二进制，支持本地/Docker/Kubernetes/Lambda 部署
- 提供 SKILL.md Agent 技能，支持 Claude Code、Codex、Cursor 等安装

## 适用场景

- 自托管一套兼容 supabase-js 的后端服务
- 用单个 YAML 文件声明式管理数据库 schema 与 RLS
- 让编码 Agent 读取并理解整个后端 schema 文件

## 场景标签

 · 领域:开发者工具/后端服务

## 证据(README 行号)

> L5: **instancez is an open-source backend as a service (BaaS) for Postgres that works with supabase-js, self-hosted or m
> L7: A single-binary, drop-in replacement for Supabase, defined in one YAML file.
> L20: - **LLM-friendly.** A simple, easy-to-understand YAML schema — tables, RLS, storage, RPC, functions — one file an L

## 星数曲线

```mermaid
xychart-beta
    title "instancez/instancez 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-27"]
    y-axis "stars" 62 --> 71
    line [63, 65, 68, 69, 70]
```

2026-11-28 63 → 2026-12-27 70（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c618f2e5e8c3` · [字段定义](../../DATASET.md)*
