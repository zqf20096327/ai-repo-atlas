# Spemakqy10k/Schemagate

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Spemakqy10k/Schemagate) · [官网](https://ashishsinha1602.github.io/schemagate/) · 个人维护

**Text-to-SQL 的模式筛选与访问控制库，只让 LLM 看到有权限的表**

面向 SQL agent 的前置层：按调用者授权对表目录做裁剪，把受限表从提示中整体剔除而非仅降低排序，同时缩减 schema token；选择器本身用 BM25 与哈希嵌入离线运行，不调用模型。支持 LangChain、LlamaIndex、MCP 及任意 SQL agent，覆盖 Postgres/Oracle/MySQL/SQL Server/SQLite。以 PyPI 包发布，单依赖 SQLAlchemy，无需 API key；托管版 schemagate.app 提供试用与付费方案。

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

- 按调用者授权过滤表目录，受限表不出现在提示中
- 默认哈希 n-gram 嵌入离线运行，跨机器结果一致，无需 API key
- 支持 LangChain、LlamaIndex、MCP 集成及 openai/anthropic/gemini/local 等 provider 后端
- 提供本地 studio 页面、浏览器演示与 docker 镜像运行方式

## 适用场景

- 为团队的 text-to-SQL 应用做按角色控制的 schema 裁剪
- 大数据库场景下减少每轮提问携带的 schema token 成本
- 避免 RLS 静默过滤导致用户把权限问题误当作数据不存在
- 在 MCP 或自定义 SQL agent 中接入身份感知的表选择

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L18: Most text-to-SQL prompts carry the whole schema, and on a big database that is most of the prompt, on every questio
> L161: itself never calls a model (BM25 plus a hashed embedder, offline,
> L196: pip install schemagate

## 星数曲线

```mermaid
xychart-beta
    title "Spemakqy10k/Schemagate 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-12-03 38 → 2026-12-05 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `3be35d0f06ea` · [字段定义](../../DATASET.md)*
