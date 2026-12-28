# oceanbase/pyseekdb

⭐ 62 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/oceanbase/pyseekdb) · [官网](https://seekdb.ai) · 组织维护 · 中文 README

**面向 seekdb/OceanBase 开发者的向量检索 Python SDK**

pyseekdb 是面向 seekdb 与 OceanBase AI 搜索的 Python SDK，支持嵌入模式与服务器模式两种连接方式，提供向量相似检索、全文检索与混合检索，API 以 collection 为核心组织应用工作流；内置多种 embedding 模型支持，并提供 collection 与数据库的管理操作。通过 pip 或 uv 安装，客户端连接已存在的数据库，高级数据库操作可借助 MySQL 兼容驱动执行 SQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一接口统一嵌入式与远程服务器两种部署模式
- 支持向量检索、全文检索及二者混合检索
- 内置多种 embedding 模型支持
- 提供 collection 与数据库管理（AdminClient）操作

## 适用场景

- 在 Python 应用中为 seekdb/OceanBase 构建向量检索
- 实现向量与全文结合的混合搜索
- 搭建 RAG 应用的检索层

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: pyseekdb is a Python SDK for seekdb and OceanBase AI search. It supports embedded and server deployments with vector
> L7: - **Unified API**: Single interface for embedded and remote server modes
> L26: pip install -U pyseekdb

## 星数曲线

```mermaid
xychart-beta
    title "oceanbase/pyseekdb 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-14", "2026-12-20", "2026-12-26", "2026-12-28"]
    y-axis "stars" 60 --> 64
    line [61, 62, 63, 62, 62]
```

2026-11-29 61 → 2026-12-28 62（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bf779c3087dc` · [字段定义](../../DATASET.md)*
