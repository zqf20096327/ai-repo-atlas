# weaviate/typescript-client

⭐ 105 · TypeScript · BSD-3-Clause · 推送 2026-12-30 · [GitHub](https://github.com/weaviate/typescript-client) · [官网](https://docs.weaviate.io/weaviate/client-libraries/typescript) · 组织维护

**Weaviate 向量数据库的官方 TypeScript 客户端**

面向 Node.js 与浏览器/边缘运行时的 Weaviate 官方 JS/TS 客户端，提供两个包：@weaviate/node 通过 REST 与 gRPC 连接服务端应用与数据写入，@weaviate/web 通过 REST 与 gRPC-Web 供浏览器与 Cloudflare Workers/Vercel 等边缘环境使用。支持集合管理与向量、关键词、混合搜索，可连接本地实例或 Weaviate Cloud（环境变量配置 URL 与 API key）。要求 Node.js 22+，支持 ESM 与 CommonJS；旧包 weaviate-client 更名迁移而来。BSD-3-Clause 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- @weaviate/node（REST/gRPC）与 @weaviate/web（REST/gRPC-Web）双包覆盖服务端与浏览器/边缘运行时
- 支持向量搜索、关键词搜索与混合搜索及集合管理
- 支持连接本地实例与 Weaviate Cloud（API key 认证）
- 配套 @weaviate/agents 包用于 Query Agent 等 Weaviate Agents

## 适用场景

- 在 Node.js 服务端脚本或数据入库流程中连接 Weaviate 读写集合
- 在浏览器或 Cloudflare Workers/Vercel 边缘运行时执行向量/混合搜索
- 从旧版 weaviate-client 或 v2 客户端迁移到新包

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: The official JavaScript and TypeScript client for Weaviate, the open-source vector database.
> L13: |`@weaviate/node`|Server-side apps, scripts and data ingestion. Talks to Weaviate over REST and gRPC.|Node.js|
> L17: For Weaviate Agents such as the Query Agent, use the companion package `@weaviate/agents`.

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/typescript-client 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-24", "2026-12-26", "2027-01-01"]
    y-axis "stars" 100 --> 106
    line [101, 102, 103, 104, 105, 105]
```

2026-12-02 101 → 2027-01-01 105（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `23aef1bb7867` · [字段定义](../../DATASET.md)*
