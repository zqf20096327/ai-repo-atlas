# cequence-io/pinecone-scala

⭐ 19 · Scala · MIT · 推送 2026-11-16 · [GitHub](https://github.com/cequence-io/pinecone-scala) · 组织维护

**Pinecone 向量数据库的异步 Scala 客户端**

覆盖 Pinecone API 全部端点的异步 Scala 客户端，操作分五类：向量（query/upsert/fetch 等）、集合、索引、推理（embedData/rerank/evaluate）与助手（含文件上传与对话），由多个 Service trait 提供。客户端自包含，仅依赖 ws-client 与 play-json，HTTP 后端可插拔（JDK/sttp/ZIO/Pekko/Akka 等），支持 Scala 2.12/2.13/3。README 注明为社区维护库，与 Pinecone 公司无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 index/vector/collection/inference/assistant 全部 API 端点
- HTTP 后端可插拔，默认 JDK java.net.http 无额外依赖
- 支持 Scala 2.12、2.13 与 3，经 sbt/Maven 引入
- 全部调用异步返回 Future

## 适用场景

- 在 Scala 应用中读写 Pinecone 向量索引
- 调用 Pinecone 的嵌入与 rerank 推理接口
- 管理 Pinecone Assistant 及其文件

## 场景标签

 · 领域:AI 基础设施/向量数据库客户端

## 证据(README 行号)

> L4: This is an intuitive async full-fledged Scala client for Pinecone API supporting all the available index, vector, co
> L14: Also, we aimed the lib to be self-contained with the fewest dependencies possible: the client depends only on `ws-c
> L16: **✔️ Important**: this is a "community-maintained" library and, as such, has no relation to Pinecone company.

## 星数曲线

```mermaid
xychart-beta
    title "cequence-io/pinecone-scala 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6c704fc24303` · [字段定义](../../DATASET.md)*
