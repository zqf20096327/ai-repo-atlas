# joranemla/codex

⭐ 63 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/joranemla/codex) · [官网](https://joranemla.github.io/codex/) · 个人维护

**面向开发者的嵌入式分析型数据库，提供进程内 SQL 查询**

README 主体为 DuckDB 的说明页：定位为进程内高性能分析数据库，采用列式向量化执行引擎，无需独立服务器，支持完整 SQL 并可读取 Parquet/CSV/JSON，单文件存储且零配置。文档以关键词、快速开始、FAQ 和许可等模板化段落组织，给出 git clone 源码获取步骤与 python -m duckdb 入口说明，采用 MIT 许可。README 内容与仓库主题标签中的 codex 技能描述不一致，可见部分未出现 AI 相关功能说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 列式向量化执行引擎
- 进程内运行，无需独立服务器
- 完整 SQL，支持 Parquet/CSV/JSON 读取
- 单文件数据库，零配置

## 适用场景

- 在本地进程内对 Parquet/CSV/JSON 数据执行 SQL 分析
- 搭建无需运维的嵌入式单文件数据库

## 场景标签

 · 领域:数据库/数据分析

## 证据(README 行号)

> L13: High-performance in-process analytical database
> L16: - Runs inside your process — no server to manage

## 星数曲线

```mermaid
xychart-beta
    title "joranemla/codex 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10 --> 67
    line [14, 63, 63]
```

2026-12-21 14 → 2026-12-25 63（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `0a5ec8157162` · [字段定义](../../DATASET.md)*
