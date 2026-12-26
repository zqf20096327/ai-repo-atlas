# Syngnat/GoNavi

⭐ 2,129 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Syngnat/GoNavi) · [官网](https://gonavi.org) · 个人维护 · 中文 README

**开发者的多数据源数据库客户端，内置 AI 助手与 MCP 接入**

基于 Wails(Go)+React 构建的跨平台数据库客户端，桌面安装包约 20–26MB，不使用 Electron 而采用系统 WebView。支持 SQL、缓存、向量、消息队列、搜索、时序及多款国产数据库共 50+ 数据源，提供虚拟化数据网格、批量 CRUD、SQL 审计、SSH 隧道等。AI 部分支持接入 OpenAI/Gemini/Claude 及自定义 OpenAI 兼容 API，可将表结构作为上下文生成/解释/优化 SQL，并通过 MCP 一键连接多种编码 Agent；密钥保留在本机，Agent 只获得工具而非原始密码。除桌面版外提供纯 Go 无头 Web 服务版、Docker 镜像与 CLI。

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

- 内置+可选驱动覆盖 SQL/缓存/向量/消息队列/搜索/时序/国产数据库
- AI 助手附加实时表结构上下文，生成/解释/优化/审查 SQL
- MCP 一键连接 Claude Code/Codex/OpenCode 等本地 CLI 或远程 Streamable HTTP
- 桌面、无头 Web Server、Docker/K8s/Helm、CLI 多种分发形态

## 适用场景

- 用一个客户端管理 MySQL/PostgreSQL/Redis/Kafka 等多种数据源
- 让 AI 基于真实表结构起草 SQL 并在 GUI 中预览执行
- 把数据库上下文安全交给编码 Agent 而不泄露密码
- 在无桌面环境的 Linux 服务器上以 Web 模式运行数据库客户端

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A high-performance cross-platform database client built with
> L56: |AI / Agents|Bolt-on or absent|**First-class MCP + multi-provider AI** (draft SQL; GUI still owns schema / edits / 
> L140: ### 🤖 AI that knows your schema

## 星数曲线

```mermaid
xychart-beta
    title "Syngnat/GoNavi 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2105 --> 2131
    line [2107, 2110, 2112, 2117, 2119, 2118, 2117, 2116, 2118, 2120, 2119, 2117, 2119, 2121, 2122, 2123, 2124, 2125, 2129, 2129]
```

2026-11-27 2,107 → 2026-12-26 2,129（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `6446a497d438` · [字段定义](../../DATASET.md)*
