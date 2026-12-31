# Syngnat/GoNavi

⭐ 2,131 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Syngnat/GoNavi) · [官网](https://gonavi.org) · 个人维护 · 中文 README

**面向开发者的多数据源数据库桌面客户端，内置 AI SQL 助手与 MCP**

以 Wails(Go)+React 构建的跨平台数据库客户端，桌面安装包约 20–26MB，另提供纯 Go 无头 Web Server 与 CLI 形态。支持 60+ 数据源（关系/缓存/向量/消息队列/搜索/时序，含国产数据库），内置/可选驱动两种模式。AI 侧提供多 provider 配置（OpenAI/Gemini/Claude/自定义 OpenAI 兼容接口）、基于表结构的 SQL 生成/解释/优化/审查、SQL 自动补全，并可通过 MCP 一键接入多种编码 agent，密钥留在本机不下发。Linux 桌面构建需 GTK3/WebKitGTK。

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

- 60+ 数据源：内置 MySQL/PostgreSQL/Redis/Milvus/Kafka 等，其余通过可选驱动代理
- AI SQL 助手：附加实时表结构上下文，生成/解释/优化/审查 SQL
- MCP 就绪：检测本地 CLI 后一键接入 Claude Code/Codex 等 agent，支持 Streamable HTTP
- 多形态分发：桌面包、纯 Go 无头 Web Server、CLI、Docker/K8s/Helm/Podman

## 适用场景

- 在一个客户端里管理关系库、Redis、向量库与消息队列
- 让 AI 基于真实表结构起草和优化 SQL
- 把结构化上下文交给编码 agent 且不泄露数据库密码
- 在无桌面的 Linux 服务器上以 Web 模式运行

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7:  A high-performance cross-platform database client built with
> L56: |AI / Agents|Bolt-on or absent|**First-class MCP + multi-provider AI** (draft SQL; GUI still owns schema / edits / 
> L142: ### 🤖 AI that knows your schema

## 星数曲线

```mermaid
xychart-beta
    title "Syngnat/GoNavi 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2111 --> 2132
    line [2112, 2117, 2119, 2118, 2117, 2116, 2118, 2120, 2119, 2117, 2119, 2121, 2122, 2123, 2124, 2125, 2129, 2130, 2131]
```

2026-12-02 2,112 → 2026-12-31 2,131（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d20155f32666` · [字段定义](../../DATASET.md)*
