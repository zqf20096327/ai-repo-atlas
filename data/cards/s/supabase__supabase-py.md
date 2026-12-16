# supabase/supabase-py

⭐ 2,647 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/supabase/supabase-py) · [官网](https://supabase.com/docs/reference/python) · 组织维护

**Python 开发者的 Supabase SDK：从 Python 查询 Postgres 与鉴权**

Supabase 官方 Python 库的 monorepo，包含 supabase、realtime、supabase_functions、storage3、postgrest、supabase_auth 等子包，对应 Auth、Storage、Functions、PostgREST、Realtime 五项服务。供在 Flask、Django、FastAPI 中使用 Python 访问 Supabase 平台的开发者使用。纯 Python 实现，支持 Python 3.12 及未到 EOL 的后续版本，仅测试 CPython（PyPy 未测试）。v3 处于早期开发，不接受外部贡献；v2 分支仅接受关键 bug 与安全修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 SDK 覆盖 Auth/Storage/Functions/PostgREST/Realtime 五项服务
- 纯 Python 实现，支持 Python 3.12+，仅在 CPython 上测试
- monorepo 组织 8 个子包，各包独立 Makefile
- 文档位于 supabase.com/docs

## 适用场景

- 在 Flask/Django/FastAPI 应用中查询 Supabase 上的 Postgres 数据
- 用 Python 做用户认证与安全策略管理
- 订阅 Supabase 的实时数据流
- 通过 Python 操作 Supabase 文件存储与 Edge Functions

## 场景标签

 · 领域:开发工具/数据库客户端

## 证据(README 行号)

> L7: Python monorepo for all Supabase libraries.
> L34: The libraries are pure Python, tested on Linux, and should work wherever CPython
> L11: > `main` holds v3, which is in early development and takes no external

## 星数曲线

```mermaid
xychart-beta
    title "supabase/supabase-py 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-16"]
    y-axis "stars" 2634 --> 2647
    line [2635, 2636, 2637, 2636, 2638, 2639, 2638, 2639, 2643, 2642, 2643, 2644, 2645, 2646, 2646]
```

2026-11-17 2,635 → 2026-12-16 2,646（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `50bedc4fe195` · [字段定义](../../DATASET.md)*
