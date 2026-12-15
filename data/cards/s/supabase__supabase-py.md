# supabase/supabase-py

⭐ 2,646 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/supabase/supabase-py) · [官网](https://supabase.com/docs/reference/python) · 组织维护

**为 Python 开发者提供的 Supabase 官方客户端库**

Supabase 全部 Python 库的 monorepo，包含 supabase、realtime、storage3、postgrest、supabase_auth、supabase_functions、supabase_utils、supabase_typegen 八个包。用途是在 Flask、Django、FastAPI 等应用中查询 Postgres、进行用户认证、文件存储、边缘函数调用与实时数据流订阅。纯 Python 实现，仅支持 CPython（3.12 及未 EOL 版本）；`main` 分支的 v3 处于早期开发且不接受外部贡献，v2 分支仅接收关键缺陷与安全修复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 8 个子包覆盖认证、存储、PostgREST、Realtime、边缘函数、类型生成
- 纯 Python 实现，仅支持 CPython，支持 Python 3.12 及未 EOL 版本
- 本地开发需 uv、make、Node.js（npx）与 Docker，对接本地 Supabase 技术栈

## 适用场景

- 在 Flask/Django/FastAPI 应用中查询与操作 Postgres
- 为 Python 应用接入 Supabase 用户认证与安全策略
- 通过客户端订阅 Supabase 实时数据流

## 场景标签

 · 领域:软件开发/数据库访问

## 证据(README 行号)

> L7: Python monorepo for all Supabase libraries.
> L16: - supabase
> L30: We support Python 3.12 and every later version that has not reached end of life.

## 星数曲线

```mermaid
xychart-beta
    title "supabase/supabase-py 星数(近 15 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-15"]
    y-axis "stars" 2634 --> 2647
    line [2635, 2636, 2637, 2636, 2638, 2639, 2638, 2639, 2643, 2642, 2643, 2644, 2645, 2646, 2646]
```

2026-11-16 2,635 → 2026-12-15 2,646（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `87409e72f471` · [字段定义](../../DATASET.md)*
