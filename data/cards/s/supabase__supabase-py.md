# supabase/supabase-py

⭐ 2,645 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/supabase/supabase-py) · [官网](https://supabase.com/docs/reference/python) · 组织维护

**Supabase 官方 Python SDK：在 Python 中访问 Postgres、认证、存储与实时流**

Supabase 的 Python 单体仓库，包含 supabase、realtime、supabase_functions、storage3、postgrest、supabase_auth、supabase_utils、supabase_typegen 等子包，供 Flask、Django、FastAPI 等应用查询 Postgres、进行用户认证、执行边缘函数、读写文件存储与实时数据流。支持 Python 3.12+（仅 CPython），纯 Python 实现并在 Linux 上测试。main 分支为 v3 早期开发版本且不接受外部贡献，v2 分支仅接受关键 bug 与安全修复。本地开发需 uv、make，测试需 Supabase CLI 与 Docker。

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

- 单仓库包含 8 个子包，覆盖认证、存储、PostgREST、Realtime、函数与类型生成
- 支持 Flask、Django、FastAPI 中查询 Postgres
- 纯 Python 实现，可在任何 CPython 可运行的环境使用
- 提供各服务最低兼容版本表与自托管升级提示

## 适用场景

- 在 FastAPI 后端接入 Supabase 数据库查询与用户认证
- 用 Python 客户端订阅 Supabase 实时数据流
- 管理 Supabase 文件存储与调用边缘函数

## 场景标签

 · 领域:数据库/后端开发工具

## 证据(README 行号)

> L7: Python monorepo for all Supabase libraries.
> L16: - supabase
> L44: The SDK supports the latest release of each Supabase service, unless a lowest

## 星数曲线

```mermaid
xychart-beta
    title "supabase/supabase-py 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2607 --> 2648
    line [2610, 2633, 2634, 2635, 2636, 2637, 2636, 2638, 2639, 2638, 2639, 2643, 2642, 2643, 2644, 2645, 2645]
```

2026-11-07 2,610 → 2026-12-07 2,645（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `08af18e6e481` · [字段定义](../../DATASET.md)*
