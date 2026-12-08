# Shah91n/weaviate-cluster-webapp

⭐ 46 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Shah91n/weaviate-cluster-webapp) · 个人维护

**给开发者的 Weaviate 集群可视化管理面板**

基于 Streamlit 的 Weaviate 向量数据库管理 Web 应用：连接本地、自建或云端集群后，提供数据浏览、集合配置查看、schema 健康诊断（压缩/副本因子/分片一致性）、RAFT 共识状态、RBAC 权限报告、多租户浏览与混合检索（BM25+向量）测试，另含备份列表与基于 Weaviate Agents API 的自然语言问答。作者明确限定用于开发、预发与测试环境，非生产规模使用；对象读取上限 1,000 条，社区项目而非 Weaviate 官方产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种连接模式（本地/自定义主机/Weaviate Cloud）与 URL 参数自动连接
- 集群诊断：分片状态、RAFT 统计、schema 健康检查、RBAC 报告
- 混合/关键词/近向量检索测试，支持多命名向量与 alpha 调参
- 基于 Weaviate Agents API 的集合自然语言问答

## 适用场景

- 开发阶段快速查看和调试 Weaviate 集合与对象数据
- 诊断 schema 配置、副本与压缩问题
- 检查 RBAC 用户角色权限与多租户状态
- 不写查询语句即可完成集合的增删改查

## 场景标签

 · 领域:数据库/开发者工具

## 证据(README 行号)

> L7: A lightweight Streamlit web app built for developers who need a quick, visual way to manage and understand their Wea
> L47: Natural language Q&A over collections via the Weaviate Agents API.
> L99: - All cluster operations use the Weaviate Python client.

## 星数曲线

```mermaid
xychart-beta
    title "Shah91n/weaviate-cluster-webapp 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-08 46 → 2026-12-08 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `eeb8d267fa6d` · [字段定义](../../DATASET.md)*
