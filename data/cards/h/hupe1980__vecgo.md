# hupe1980/vecgo

⭐ 25 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hupe1980/vecgo) · [官网](https://hupe1980.github.io/vecgo/) · 个人维护

**Go 内嵌向量数据库：向量/BM25/混合检索与版本化存储**

以 Go 库形式嵌入应用的向量数据库，在同一引擎内提供向量检索、BM25 关键词检索与混合检索，支持带类型的元数据过滤、对候选 ID 集合的精确重排，以及基于版本的写入管理。数据可持久化到本地磁盘或 S3/MinIO 远程存储，支持磁盘缓存配置与打开时数据校验。开发者通过 go get 引入模块，用 vecgo.Open 打开索引后调用 Search、TextSearch、HybridSearch 等 API；一个目录/前缀限一个写入者，提交需检查 Commit 错误，vacuum 不保证物理删除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一库内提供向量、BM25 与混合三种检索
- 带类型元数据过滤与候选 ID 短名单精确重排
- 版本化写入（CommitVersion/ListVersions）与磁盘、S3、MinIO 存储
- WithVerification 打开时全量数据校验

## 适用场景

- 在 Go 应用内嵌 RAG 的向量与关键词检索
- 按元数据过滤条件检索嵌入向量记录
- 把索引数据持久化到 S3/MinIO 并按版本回滚

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: Vecgo is an embedded vector database for Go. Run vector, BM25 and hybrid search in your application. Filter by typed
> L33: |Combine semantic and keyword ranks|`db.HybridSearch(ctx, vector, text, k, 60)`|

## 星数曲线

```mermaid
xychart-beta
    title "hupe1980/vecgo 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-31 25 → 2027-01-02 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2df14ec37ea1` · [字段定义](../../DATASET.md)*
