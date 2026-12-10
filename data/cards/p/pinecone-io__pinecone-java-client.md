# pinecone-io/pinecone-java-client

⭐ 51 · Java · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/pinecone-io/pinecone-java-client) · [官网](https://www.pinecone.io) · 组织维护

**Pinecone 向量数据库的官方 Java SDK：JVM 应用接入向量索引**

Pinecone 官方提供的 Java 客户端，让 JVM 应用与 Pinecone 服务交互。覆盖控制面操作（创建/列出/描述/删除 serverless、pod、BYOC 索引，配置读容量、元数据 schema、副本缩放、删除保护）与数据面操作（upsert、query、fetch、update、delete 向量，索引统计）。支持 API key 初始化、自定义 OkHttpClient、HTTP 代理、关闭数据面 TLS（用于本地 emulator），并可捕获响应元数据对接 OpenTelemetry/Prometheus 等可观测性工具。需 Java 1.8 以上及 Pinecone 账号 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制面：创建 serverless/pod/BYOC 索引并管理读容量、schema、副本与删除保护
- 数据面：upsert/query/fetch/update/delete 向量与索引统计
- 响应元数据监听器，输出延迟与读写单元等指标，可对接 OpenTelemetry/Prometheus/Datadog
- Maven Central 依赖与捆绑全部依赖的 uberjar 两种引入方式

## 适用场景

- Java 应用中向 Pinecone 写入并检索向量
- 以代码方式管理向量索引的生命周期与配置
- 为向量操作接入延迟监控与可观测性体系

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L3: The Pinecone Java SDK lets JVM applications interact with Pinecone services.
> L11: *pinecone-client* can be installed from Maven Central for use as a maven dependency in the following ways:
> L126: Operations related to the building and managing of Pinecone indexes are called control plane operations.

## 星数曲线

```mermaid
xychart-beta
    title "pinecone-io/pinecone-java-client 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-11 51 → 2026-12-10 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8308beaa4001` · [字段定义](../../DATASET.md)*
