# Syngnat/GoNavi

⭐ 2,117 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Syngnat/GoNavi) · [官网](https://gonavi.org) · 个人维护 · 中文 README

**跨平台多数据源数据库客户端，带 schema 感知 AI 助手与 MCP**

基于 Wails（Go）+ React 构建的桌面数据库客户端，安装包约 20–26MB，使用系统 WebView 而非 Electron。内置支持 MySQL、PostgreSQL、Oracle、Redis、向量库、消息队列等数据源，另可通过可选驱动代理接入约 40 种数据库。AI 部分：附加表 schema 作为上下文生成/解释/优化 SQL，支持 OpenAI、Gemini、Claude 及自定义 OpenAI 兼容 API；检测本地 CLI 后可一键接入多种编码 agent，密钥保留在本机不外发。还提供 SQL 审计中心、执行历史、SSH 隧道、Web Server 模式与 Docker/K8s 打包。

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

- AI 助手附加实时表 schema，提供生成/解释/优化/审查 SQL 的 slash 命令
- MCP 就绪：检测本地 CLI 后一键连接多种编码 agent，支持 Streamable HTTP
- 内置 12 类数据源 + 可选驱动代理覆盖约 40 种数据库（含多款国产库）
- 虚拟化 DataGrid、批量 CRUD、SQL 审计中心与脱敏日志

## 适用场景

- 用一个客户端管理关系库、缓存、向量库和消息队列
- 让 AI 基于真实表结构生成并检查 SQL
- 把结构化上下文交给编码 agent 且不泄漏数据库密码
- 国产数据库（达梦/人大金仓/OceanBase 等）的日常查询运维

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  A high-performance cross-platform database client built with
> L123: ### 🤖 AI that knows your schema
> L54: |AI / Agents|Bolt-on or absent|**First-class MCP + multi-provider AI** (draft SQL; GUI still owns schema / edits / 

## 星数曲线

```mermaid
xychart-beta
    title "Syngnat/GoNavi 星数(近 18 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 2093 --> 2122
    line [2095, 2100, 2103, 2104, 2107, 2106, 2107, 2110, 2112, 2117, 2119, 2118, 2117, 2116, 2118, 2120, 2119, 2119]
```

2026-11-15 2,095 → 2026-12-14 2,119（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f54367035a0c` · [字段定义](../../DATASET.md)*
