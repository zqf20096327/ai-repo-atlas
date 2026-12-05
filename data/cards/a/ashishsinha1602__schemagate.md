# ashishsinha1602/schemagate

⭐ 129 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/ashishsinha1602/schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**Text-to-SQL 场景的权限感知 schema 选择库：只把调用者可读的表给 LLM**

面向构建或使用 SQL agent 的开发者的 Python 库：在查询前按调用者的授权过滤数据库目录，只向模型发送其可读且与问题相关的表，避免 RLS 静默过滤导致「查无数据」的误导回答。选择器不调用模型（BM25 加哈希嵌入，离线运行）；可选生成回答时支持多家模型服务。唯一必需依赖 SQLAlchemy，可选 extras 按数据库驱动与模型服务安装，提供 pip、Docker 镜像、浏览器页面与托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按调用者授权过滤表，受限表不进入 prompt（缺失而非低排）
- 选择器不调用模型：BM25+哈希嵌入离线运行，结果字节级一致
- 支持 LangChain、LlamaIndex、MCP 等 SQL agent 集成
- pip 安装，唯一必需依赖 SQLAlchemy，无需 API key

## 适用场景

- 为多用户 SQL agent 控制每人可见的表
- 大 schema 数据库上缩减 text-to-SQL prompt token 开销
- 排查 RLS 下「no records found」类误导性回答
- Oracle/Postgres/MySQL/SQL Server 环境接入 NL2SQL

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L18: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L195: That's the whole thing. One dependency (SQLAlchemy), no API key, no model
> L157: itself never calls a model (BM25 plus a hashed embedder, offline,

## 星数曲线

```mermaid
xychart-beta
    title "ashishsinha1602/schemagate 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-20", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 122 --> 184
    line [179, 154, 140, 135, 136, 137, 128, 127, 128, 129, 129]
```

2026-11-02 179 → 2026-12-05 129（-50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0d7e578a3dcb` · [字段定义](../../DATASET.md)*
