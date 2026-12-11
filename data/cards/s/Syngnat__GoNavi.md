# Syngnat/GoNavi

⭐ 2,118 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Syngnat/GoNavi) · [官网](https://gonavi.org) · 组织维护 · 中文 README

**给开发者的高性能多数据源桌面数据库客户端，带 AI 助手**

基于 Wails（Go）+ React 构建的跨平台数据库客户端，安装包约 20–26MB，采用系统 WebView 而非 Electron。内置支持 MySQL、PostgreSQL、Oracle、Redis、Kafka、Milvus 等数据源，另有大量可选驱动（含达梦、人大金仓等国产数据库），覆盖关系型、缓存、向量、消息队列、搜索与时序数据库。AI 部分：将表结构作为上下文生成 SQL 的助手，接入 OpenAI/Gemini/Claude 或自定义 OpenAI 兼容 API；检测本地 MCP CLI 后一键连接多个编码 Agent，密钥保留在本机不外发。提供桌面与 Web Server 两种模式，支持 Docker/K8s/Helm/Podman 打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 12 种数据源 + 可选驱动代理覆盖 40+ 种（含国产数据库）
- Schema 感知 AI 助手：生成/解释/优化/审查 SQL 的斜杠命令
- MCP 一键连接 Claude Code / Codex / OpenCode 等编码 Agent，密钥留本机
- 虚拟化 DataGrid、批量 CRUD、事务提交/回滚与 SQL 审计中心

## 适用场景

- 用一个客户端管理 MySQL、Redis、Kafka、Milvus 等多种数据源
- 让 AI 基于表结构生成 SQL 并在 GUI 中预览/插入/执行
- 把结构化上下文交给编码 Agent 而不泄露数据库密码
- 国产数据库（达梦、OceanBase、GBase 等）的日常查询与运维

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L54: |AI / Agents|Bolt-on or absent|**First-class MCP + multi-provider AI** (draft SQL; GUI still owns schema / edits / 
> L123: ### 🤖 AI that knows your schema
> L163: |**Built-in**|MySQL · GoldenDB · PostgreSQL · Oracle · Redis · Chroma · Qdrant · Milvus · RocketMQ · MQTT · Kafka 

## 星数曲线

```mermaid
xychart-beta
    title "Syngnat/GoNavi 星数(近 17 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2091 --> 2121
    line [2093, 2095, 2100, 2103, 2104, 2107, 2106, 2107, 2110, 2112, 2117, 2119, 2118, 2117, 2116, 2118, 2118]
```

2026-11-12 2,093 → 2026-12-11 2,118（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4b57bba01518` · [字段定义](../../DATASET.md)*
