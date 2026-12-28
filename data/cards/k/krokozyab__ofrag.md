# krokozyab/ofrag

⭐ 19 · 推送 2026-12-26 · [GitHub](https://github.com/krokozyab/ofrag) · [官网](https://oraclefusionsql.com) · 个人维护

**把 AI 助手接入 Oracle Fusion 的 MCP 服务器：查表、跑 SQL、排障**

ofrag 是一个连接 AI 助手与 Oracle Fusion Cloud 环境的 MCP 服务器，在工作站本地运行。内置 DuckDB 数据字典（27,800 张表/110 万列）供本地检索 schema 与 join 条件，SQL 经管理员上传的 BI Publisher 报告以用户自身权限执行，支持 DEV/TEST/PROD 多环境、REST 调用、FBDI 文件检查与 Oracle Integration 追踪。提供 56 个工具，含只读模式开关；另可脱离 Fusion 使用 25 MB 演示数据库。需申请许可文件，支持 macOS Apple Silicon 与 Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 DuckDB 数据字典：27,800 张表、110 万列，schema 检索不产生 Fusion 查询
- 56 个 MCP 工具，覆盖 SQL、REST、BI Publisher、ESS 调度与审计
- OFMCP_READ_ONLY=true 可拒绝所有改数操作，REST 仅接受 GET/HEAD/OPTIONS
- 无 Fusion 时可用 25 MB 演示库离线编写和测试 SQL

## 适用场景

- 让 AI 助手为 BI Publisher 编写并测试 AP 发票查询
- 核对总账与子分类账、定位未过账条目
- 分析失败的 FBDI 导入并按原因分组
- 上线前对比 TEST 与 PROD 的设置差异

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L1: ofrag: an MCP server for Oracle Fusion Cloud
> L20: ofrag connects an AI assistant to your Oracle Fusion environment through the
> L21: Model Context Protocol (MCP). The assistant looks up

## 星数曲线

```mermaid
xychart-beta
    title "krokozyab/ofrag 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-26", "2026-12-28"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-29 18 → 2026-12-28 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c64d1776ca7b` · [字段定义](../../DATASET.md)*
