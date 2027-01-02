# SteamedBread2333/imprint

⭐ 12 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/SteamedBread2333/imprint) · [官网](https://steamedbread2333.github.io/imprint-online-test) · 个人维护 · 中文 README

**为 AI 编码代理持久化项目规则的 CLI+MCP 记忆库**

以 Go 编写的 CLI 与 MCP 服务器，将用户与代理的对话转化为带证据、状态与作用域的规则条目，写入本地 SQLite（WAL）库；提供 ADD/REINFORCE/SUPERSEDE/IGNORE 四类写循环，支持 find 召回、supersede 替换、sweep 衰减与 forget 删除，并可索引 docs/.cursor/rules 等 markdown 根目录，在 find 结果中返回规则、文档与链接。可选 embed sidecar 做语义去重（默认关闭），desk 插件提供浏览器图形审计。面向使用 Cursor、Claude Code 等编辑器代理的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 MCP 双接入方式，--json 输出机器可读结果
- 规则生命周期：add/reinforce/supersede/sweep/forget 与状态追踪
- shelves 索引 markdown 根目录，find 同时返回 rules/documents/links
- 字段级隐私检查，拒绝 secrets/PEM/证件号与工作区外路径

## 适用场景

- 让编码代理记住项目的命名与架构约定并在下次编辑前召回
- 规则变更时以 supersede 保留历史并追溯继承
- 用 imprint report 审计规则冲突、重复与零召回条目

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Conversation becomes durable rules. The agent classifies each turn, links rules to project docs, and recalls before
> L36: Mount imprint MCP in your editor (docs/mcp.md). CLI fallback: `imprint --json`.
> L87: Shelves indexes markdown under `roots` (e.g. `docs/`, `.cursor/rules/`). One MCP mount (`imprint-mcp`); with shelve

## 星数曲线

```mermaid
xychart-beta
    title "SteamedBread2333/imprint 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-12-09", "2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 8 --> 13
    line [9, 10, 11, 12, 12]
```

2026-10-30 9 → 2027-01-02 12（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f03338e3c030` · [字段定义](../../DATASET.md)*
