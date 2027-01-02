# Syngnat/GoNavi

⭐ 2,135 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Syngnat/GoNavi) · [官网](https://gonavi.org) · 组织维护 · 中文 README

**给开发者用的多数据源数据库桌面客户端，内置 AI 助手与 MCP**

基于 Wails（Go）+ React 构建的跨平台数据库客户端，安装包约 20–26MB，不使用 Electron 而采用 Go + 系统 WebView。支持 60+ 数据源（内置 MySQL/PostgreSQL/Redis/Kafka/Milvus 等 12 种，其余可选驱动代理），覆盖 SQL 查询、数据编辑、导出、审计日志、SSH 隧道等。AI 部分：接入 OpenAI/Gemini/Claude/自定义 OpenAI 兼容 API 生成、解释、优化 SQL，附着表结构上下文，并通过 MCP 一键连接本地编码代理；密钥留在本机不下发。提供桌面包、无头 Web Server、CLI 与 Docker 四种形态。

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

- 60+ 数据源接入：SQL/缓存/向量/消息队列/搜索/时序/国产数据库
- AI SQL 助手：多 provider 配置、表结构上下文、生成/解释/优化/审查
- MCP 就绪：检测本地 CLI 后一键连接 Claude Code/Codex 等，或 Streamable HTTP 远程接入
- 四种发布形态：桌面安装包、纯 Go 无头 Web Server、CLI、Docker/K8s/Helm

## 适用场景

- 用一个客户端管理 MySQL/Redis/Kafka/Milvus 等多种数据源
- 让 AI 根据真实表结构起草、解释和优化 SQL
- 把结构化数据库上下文交给编码代理而不泄漏密码
- 国产数据库（达梦/人大金仓/OceanBase 等）的日常查询运维

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A high-performance cross-platform database client built with
> L142: ### 🤖 AI that knows your schema
> L146: - **MCP**: after detecting a locally installed CLI, one-click connect Claude Code / Codex / OpenCode / ZCode / Dee

## 星数曲线

```mermaid
xychart-beta
    title "Syngnat/GoNavi 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2114 --> 2138
    line [2117, 2119, 2118, 2117, 2116, 2118, 2120, 2119, 2117, 2119, 2121, 2122, 2123, 2124, 2125, 2129, 2130, 2131, 2136, 2136]
```

2026-12-04 2,117 → 2027-01-02 2,136（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `07a421e93c89` · [字段定义](../../DATASET.md)*
