# instancez/instancez

⭐ 69 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/instancez/instancez) · [官网](https://instancez.ai) · 组织维护

**单个二进制的 Supabase 自托管替代后端，YAML 定义 schema**

以单一 Go 二进制交付的后端服务，兼容 @supabase/supabase-js 客户端，提供 auth（密码/magic link/OAuth/匿名/MFA）、PostgREST 风格 REST、RPC、存储、RLS 与 realtime/websockets。schema 用一个声明式 YAML 文件定义，`inz dev` 自动 diff 并应用迁移，无需手写迁移文件。支持本地、Docker、Kubernetes、AWS Lambda 自托管，也可部署到 instancez Cloud。存储仅支持 JPEG/PNG，auth 不含手机/SMS。附带面向编码 agent 的 SKILL.md 技能文件。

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

- 一个 YAML 文件即 schema，自动 diff 出增量迁移
- 兼容 supabase-js 客户端（auth/REST/RPC/storage）
- 单二进制自包含，可本地/Docker/VM/AWS Lambda 运行
- 内置 dashboard，schema 编辑以 live diff 形式确认

## 适用场景

- 用 YAML 描述并自托管一个带认证与 RLS 的后端
- 把现有 Supabase 客户端指向新后端
- 让编码 agent 读取并维护应用 schema
- 部署到 Lambda/K8s 等多种环境

## 场景标签

 · 领域:后端开发/数据库基础设施

## 证据(README 行号)

> L5: **An LLM-friendly, single-binary, drop-in replacement to Supabase.**
> L17: - **One YAML file is the schema.** Edit `instancez.yaml` and instancez diffs it against the live database, applying
> L18: - **Compatible with Supabase clients** (`@supabase/supabase-js`, and others). Point your existing client at instanc

## 星数曲线

```mermaid
xychart-beta
    title "instancez/instancez 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-24"]
    y-axis "stars" 62 --> 70
    line [63, 65, 68, 69, 69]
```

2026-11-25 63 → 2026-12-24 69（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9a7817564c2b` · [字段定义](../../DATASET.md)*
