# Syngnat/GoNavi

⭐ 2,129 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Syngnat/GoNavi) · [官网](https://gonavi.org) · 个人维护 · 中文 README

**面向开发者的多数据源数据库客户端，内置 AI 助手与 MCP**

基于 Wails (Go) + React 构建的跨平台数据库客户端，提供桌面、纯 Go 无头 Web Server、CLI 三种形态。支持 50+ 数据源（SQL、缓存、向量库、消息队列、搜索、时序及达梦/人大金仓/OceanBase 等国产数据库），功能覆盖查询、编辑、审计、SSH 隧道、导出等。AI 部分：接入 OpenAI/Gemini/Claude 及自定义 OpenAI 兼容 API，基于表结构生成/解释/优化 SQL，并通过 MCP 一键连接 Claude Code 等 agent CLI，密钥保留在本机不外泄。安装包约 20-26 MB，桌面 GUI 依赖 GTK3/WebKitGTK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 12 种数据源 + 40 余种可选驱动 agent，覆盖国产数据库
- schema 感知 AI 助手：生成/解释/优化/审查 SQL
- MCP 一键连接 Claude Code/Codex 等本地 CLI 或远程 Streamable HTTP agent
- 桌面 / 无头 Web Server / CLI 三种运行形态，Docker/K8s/Helm 打包

## 适用场景

- 用一个客户端管理 MySQL、Redis、Kafka、Milvus 等多种数据源
- 让 AI 根据真实表结构起草并优化 SQL
- 国产数据库（达梦、人大金仓、OceanBase 等）的日常查询运维
- 无桌面环境的 Linux 服务器上以 Web Server 模式提供数据库访问

## 场景标签

 · 领域:开发者工具/数据库

## 证据(README 行号)

> L56: |AI / Agents|Bolt-on or absent|**First-class MCP + multi-provider AI** (draft SQL; GUI still owns schema / edits / 
> L139: ### 🤖 AI that knows your schema
> L163: - Desktop + **Web Server** mode

## 星数曲线

```mermaid
xychart-beta
    title "Syngnat/GoNavi 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2105 --> 2126
    line [2106, 2107, 2110, 2112, 2117, 2119, 2118, 2117, 2116, 2118, 2120, 2119, 2117, 2119, 2121, 2122, 2123, 2124, 2125]
```

2026-11-25 2,106 → 2026-12-24 2,125（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d3a5aea120e7` · [字段定义](../../DATASET.md)*
