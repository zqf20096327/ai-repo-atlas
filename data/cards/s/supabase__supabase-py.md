# supabase/supabase-py

⭐ 2,643 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/supabase/supabase-py) · [官网](https://supabase.com/docs/reference/python) · 组织维护

**Supabase 的 Python 客户端库：在 Python 中访问 Postgres 与认证等服务**

Supabase 官方 Python 库的 monorepo，包含 supabase、realtime、supabase_functions、storage3、postgrest、supabase_auth、supabase_utils、supabase_typegen 八个子包，用于在 Flask、Django、FastAPI 等应用中查询 Postgres、进行用户认证、调用 Edge Functions、访问文件存储与实时数据流。README 说明仅保证与各 Supabase 服务最新版本的兼容性，main 分支的 v3 处于早期开发且不接受外部贡献，v2 分支只接受关键修复。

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

- 8 个子包覆盖数据库、认证、存储、Edge Functions、Realtime 与 typegen
- 纯 Python 实现，支持 CPython 所在的 Linux/macOS/Windows 平台
- 提供 GitHub OAuth、数据加载等使用示例与官方文档链接
- make/uv 组织的 monorepo 开发与测试工作流

## 适用场景

- 在 Flask/Django/FastAPI 应用中连接 Supabase 查询 Postgres
- 用 Python 实现用户认证与授权策略
- 客户端订阅 Supabase 实时数据流
- 访问 Supabase 文件存储与 Edge Functions

## 场景标签

 · 领域:软件开发/数据库与后端服务接入

## 证据(README 行号)

> L7: Python monorepo for all Supabase libraries.
> L14: - supabase
> L53: |Service|SDK package|Server releases|Lowest supported version|

## 星数曲线

```mermaid
xychart-beta
    title "supabase/supabase-py 星数(近 16 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 2607 --> 2646
    line [2621, 2610, 2633, 2634, 2635, 2636, 2637, 2636, 2638, 2639, 2638, 2639, 2643, 2642, 2643, 2643]
```

2026-11-01 2,621 → 2026-12-04 2,643（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `102b20bec151` · [字段定义](../../DATASET.md)*
