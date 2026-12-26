# upstash/context7

⭐ 66,959 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/upstash/context7) · [官网](https://context7.com) · 组织维护

**为编码 Agent 提供最新版本库文档的 MCP 服务与 CLI**

Context7 从源头拉取最新的、版本特定的库文档与代码示例，注入编码 Agent 的上下文。提供两种模式：CLI + Skills（通过 ctx7 命令取文档，无需 MCP）和 MCP 模式（注册 MCP 服务器，Agent 原生调用文档工具）。支持指定库 ID 与版本匹配，可通过规则自动触发。本仓库托管 MCP 服务器源码，API 后端与爬取引擎为私有组件。使用 MIT 许可，API key 可选以获得更高限速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,135 位贡献者
- 涨星:近 1 天 **+75**(自 20261016 起算)
- 安装:npm 包 `ctx7` 月下载 172,502
- 平台:— · 协议:MCP

## 能力要点

- CLI+Skills 与 MCP 两种接入模式
- 按库 ID 与版本精确检索文档
- 支持 30+ MCP 客户端的手动安装说明
- 提供 MCP 服务器、CLI、TypeScript SDK 等多个 npm 包

## 适用场景

- 让编码 Agent 检索所用库的最新文档和代码示例
- 避免基于过时训练数据生成不存在的 API
- 为特定库版本查询配置与使用步骤

## 场景标签

`编码 Agent` `RAG` · 领域:编码与开发

## 证据(README 行号)

> L21: Context7 pulls up-to-date, version-specific documentation and code examples straight from the source — and gives th
> L41: - **CLI + Skills** — installs a skill that guides your agent to fetch docs using `ctx7` CLI commands (no MCP requir
> L42: - **MCP** — registers a Context7 MCP server so your agent can call documentation tools natively
> L138: 2- This repository hosts the MCP server’s source code. The supporting components — API backend, parsing engine, an

## 星数曲线

```mermaid
xychart-beta
    title "upstash/context7 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 65379 --> 67102
    line [65522, 65555, 65587, 65647, 65712, 65785, 65827, 65883, 65938, 65983, 66064, 66188, 66236, 66267, 66325, 66367, 66442, 66479, 66556, 66616, 66673, 66730, 66782, 66822, 66870, 66913, 66959]
```

2026-11-27 65,522 → 2026-12-26 66,959（+1,437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c362564d5ccf` · [字段定义](../../DATASET.md)*
