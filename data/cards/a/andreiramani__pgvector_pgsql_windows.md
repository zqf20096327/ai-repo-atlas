# andreiramani/pgvector_pgsql_windows

⭐ 247 · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/andreiramani/pgvector_pgsql_windows) · 个人维护

**为 Windows x64 用户提供 PostgreSQL pgvector 扩展的预编译二进制**

该项目发布在 Microsoft Windows 环境中本地编译的 pgvector 扩展二进制（zip 格式），供 Windows x64 平台的 PostgreSQL 用户安装使用，免去自行编译。使用方式：解压到 PostgreSQL 的 share/extension 目录，通过 CREATE EXTENSION vector 激活，升级通过 ALTER EXTENSION vector UPDATE 完成。声明为非官方发行版；pgvector v1.0.0 起不再支持 PostgreSQL 13/14，对应版本停留在 v0.8.7。安装细节需查阅发布包内 readme.txt 与 wiki。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Windows x64 环境下编译的 pgvector 二进制发行包
- 安装方式：解压 zip 至 share/extension 目录并 CREATE EXTENSION vector
- 声明为非官方发行版，版本信息见 GitHub Releases 与 wiki
- PostgreSQL 13/14 最高兼容版本为 v0.8.7

## 适用场景

- 在 Windows 上为 PostgreSQL 启用向量存储与相似度检索能力
- 搭建 RAG 类应用所需的向量数据库扩展
- 已有 pgvector 部署在 Windows 上的版本升级

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L1: # pgvector binary compile, Microsoft Windows x64, PostgreSQL
> L12: > **PostgreSQL 13 & 14 compatibility:** Starting with `pgvector` v1.0.0, PostgreSQL 13 and 14 are no longer support
> L38:    CREATE EXTENSION vector;

## 星数曲线

```mermaid
xychart-beta
    title "andreiramani/pgvector_pgsql_windows 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 236 --> 248
    line [237, 238, 239, 240, 241, 243, 245, 246, 247, 247]
```

2026-12-02 237 → 2026-12-31 247（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2196bf63b470` · [字段定义](../../DATASET.md)*
