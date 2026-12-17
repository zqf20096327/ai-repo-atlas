# Syngnat/GoNavi

⭐ 2,121 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Syngnat/GoNavi) · [官网](https://gonavi.org) · 组织维护 · 中文 README

**多数据源数据库桌面客户端，内置 AI 起草 SQL 并支持 MCP 接入**

基于 Wails (Go) + React 构建的跨平台数据库客户端，安装包约 20–26 MB，不依赖 Electron。内置支持 MySQL、PostgreSQL、Oracle、Redis、向量库与消息队列等数据源，另可通过可选驱动代理接入达梦、人大金仓、OceanBase 等 40+ 种数据源。AI 部分支持 OpenAI、Gemini、Claude 及 OpenAI 兼容 API，将表结构作为上下文生成、解释、优化 SQL；可检测本地 CLI 后一键接入 Claude Code 等 agent，密钥保留在宿主机。提供 SQL 审计中心、执行日志、桌面与 Web Server 双模式。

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

- Go + 系统 WebView (Wails) 构建，安装包约 20–26 MB
- 内置 12 类数据源，40+ 可选驱动代理，覆盖国产数据库
- AI 助手附表结构上下文，支持生成/解释/优化/审查 SQL 斜杠命令
- MCP 一键接入 Claude Code/Codex 等 agent，密钥不离开宿主机

## 适用场景

- 用单一客户端管理关系库、缓存、向量库和消息队列
- 让 AI 依据真实表结构起草并优化 SQL
- 把数据库结构化上下文交给编码 agent 而不泄露密码
- 国产数据库（达梦/人大金仓/OceanBase 等）的日常查询与运维

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  A high-performance cross-platform database client built with
> L56: |AI / Agents|Bolt-on or absent|**First-class MCP + multi-provider AI** (draft SQL; GUI still owns schema / edits / 
> L125: ### 🤖 AI that knows your schema

## 星数曲线

```mermaid
xychart-beta
    title "Syngnat/GoNavi 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2102 --> 2121
    line [2103, 2104, 2107, 2106, 2107, 2110, 2112, 2117, 2119, 2118, 2117, 2116, 2118, 2120, 2119, 2117, 2119, 2119]
```

2026-11-18 2,103 → 2026-12-17 2,119（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `258bd5ff27eb` · [字段定义](../../DATASET.md)*
