# Hemantdong9179/weaviate

⭐ 673 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Hemantdong9179/weaviate) · [官网](https://hemantdong9179.github.io/weaviate/) · 个人维护

**Weaviate 向量数据库在 Windows 上自托管的参考文档页**

该仓库内容为一份面向 Windows 10/11 用户的 Weaviate 向量数据库参考页面，以虚构用户访谈形式展开：描述用 Docker 容器部署、通过 REST API 推送 schema、手写 collection 定义、用 GraphQL 执行 nearVector 与 hybrid 检索、调整 alpha 参数、批导入与 batch delete、备份 API 快照等日常工作流。附设置按钮与在线参考页链接。仓库本身不包含可安装的软件产物，MIT 许可声明标注为 v1.0 参考类型页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以访谈形式记录 Weaviate 在 Windows 上自托管的完整工作流
- 涵盖 REST API 建 schema、GraphQL 混合检索、批量导入与删除
- 包含 vectorizer 模块配置、备份快照等实践话题

## 适用场景

- 在 Windows 上自托管 Weaviate 做语义/混合搜索时查阅参考
- 法律科技等场景中为合同条款建立向量索引与检索
- 了解 collection schema 手工定义与 vectorizer 配置的流程

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L1: Weaviate - Open Source Vector Database for Windows 10/11
> L20: A backend engineer at a small legal-tech shop, running Weaviate on Windows for two years. The user indexes contract
> L32: A fresh Docker container on the Windows machine, then a schema file pushed through the REST API. The user defines c

## 星数曲线

```mermaid
xychart-beta
    title "Hemantdong9179/weaviate 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 637
    line [46, 180, 259, 369, 430, 503, 572, 584, 584]
```

2026-12-24 46 → 2027-01-02 584（+538）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `59ef6144af25` · [字段定义](../../DATASET.md)*
