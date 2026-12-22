# muleyprasad/weaviate-studio

⭐ 18 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/muleyprasad/weaviate-studio) · [官网](https://marketplace.visualstudio.com/items?itemName=prasadmuley.weaviate-studio) · 个人维护

**VS Code 中的 Weaviate 向量库管理与 GraphQL 查询插件**

以 VS Code 扩展形式提供的 Weaviate 向量数据库管理工具：连接多个本地/自托管/云实例，提供交互式数据浏览器（10+ 过滤算符、四种向量检索模式、MMR 多样性）、Monaco GraphQL 编辑器、schema 浏览与集合创建、RBAC 用户/角色管理、只读模式、备份恢复（filesystem/S3/GCS/Azure）与集群健康监控。生成式搜索依赖 Weaviate 服务端 generative 配置，扩展本身无需额外 API key。凭据存于 VS Code secret storage。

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

- 四种向量检索模式（Text/Object/Vector/Hybrid）与 MMR、Boost 重排
- 多集合 RAG 聊天界面，带来源归属与检索上下文视图
- RBAC 管理、API key 轮换、连接级只读保护
- 备份恢复多后端支持与集群健康监控

## 适用场景

- 在 VS Code 内浏览、过滤和编辑 Weaviate 集合数据
- 通过自然语言对多个集合做 RAG 查询并查看来源
- 管理 Weaviate 用户角色与生产环境备份恢复
- 防止误操作地以只读方式连接生产库

## 场景标签

`向量数据库` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L9: **A powerful VS Code extension for managing Weaviate vector databases with an intuitive GraphQL
> L41: - **Generative Search:** Ask natural-language questions across one or more collections—configure top-k results per 
> L153: - Relies on Weaviate's server-side generative config—no additional API keys needed in the extension

## 星数曲线

```mermaid
xychart-beta
    title "muleyprasad/weaviate-studio 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `43514c4059d7` · [字段定义](../../DATASET.md)*
