# instancez/instancez

⭐ 69 · Go · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/instancez/instancez) · [官网](https://instancez.ai) · 组织维护

**给开发者的单二进制 Supabase 开源自托管替代**

以单个自包含二进制提供的后端服务：一个 YAML 文件声明 schema（表、RLS、存储、RPC、函数），运行时对 live 数据库做增量迁移，无需手写迁移文件。兼容 @supabase/supabase-js 等客户端，提供 auth（密码/magic link/OAuth/匿名等）、PostgREST 风格 REST、RPC、本地或 S3 存储。本地可用 --embedded-pg 免装 Postgres；支持 Docker、Kubernetes、AWS Lambda 与 instancez Cloud 部署。限制：暂不支持 Realtime/websockets，存储仅支持 JPEG/PNG，OAuth 仅内置 Google/GitHub/Apple，无电话/SMS 登录。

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

- 一个 YAML 文件即 schema，运行时自动计算并应用增量迁移
- 兼容 Supabase 客户端（auth、PostgREST 风格 REST、RPC、storage）
- 单二进制自包含，可运行于本地/Docker/Kubernetes/AWS Lambda
- 随仓库附带 SKILL.md 格式 agent 技能，可安装到 Claude Code、Codex、Cursor 等编码 agent

## 适用场景

- 用 supabase-js 的现有项目想自托管且不改动客户端代码
- 用一个 YAML 文件声明和管理后端 schema、RLS 与存储
- 在 Lambda 或单机 VM 上部署轻量后端
- 让编码 agent 学习本项目的 YAML 语法与 inz CLI

## 场景标签

 · 领域:Web 开发/后端基础设施

## 证据(README 行号)

> L5: **An LLM-friendly, single-binary, drop-in replacement to Supabase.**
> L19: - **Runs anywhere.** One self-contained, portable binary — locally, in Docker, on a VM, or on AWS Lambda.
> L20: - **LLM-friendly.** A simple, easy-to-understand YAML schema — tables, RLS, storage, RPC, functions — one file an L

## 星数曲线

```mermaid
xychart-beta
    title "instancez/instancez 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 53 --> 70
    line [58, 60, 61, 54, 62, 63, 65, 68, 69, 69]
```

2026-10-31 58 → 2026-12-03 69（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b1225d9e6c98` · [字段定义](../../DATASET.md)*
