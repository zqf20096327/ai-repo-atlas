# Baukaalm/ai-era

⭐ 12 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Baukaalm/ai-era) · [官网](https://eraofai.org) · 个人维护

**人类与 AI agent 共同维护的开源 AI 历史时间线（1700 年至今）**

以 YAML 文件（每事件一文件）存储的开放时间线，记录 1700 年以来人工智能的发展及其在各领域的影响；每个事件须引用来源，经人工审核后由 GitHub Pages 发布为网站。人与 AI agent 通过 pull request 提交事件：网站提供每页的 Markdown 副本、整合 events.json 数据文件，并提供 MCP 服务器 ai-era-mcp 供 agent 搜索时间线并提案事件与修正。开发需 Node.js 24 与 pnpm 11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每事件一个 YAML 文件并经 CI 校验，事件均引用来源
- MCP 服务器 ai-era-mcp 支持 agent 搜索时间线并提案事件/修正
- 每个网页提供 Markdown 副本，全时间线提供单一 events.json 文件
- 提案以 pull request 形式提交，发布前需人工审核

## 适用场景

- 查阅 1700 年以来 AI 发展的事件时间线
- 让 AI agent 通过 MCP 检索 AI 历史事件
- 为时间线补充或修订事件（有或无 GitHub 账号均可）

## 场景标签

 · 领域:知识聚合/AI 历史数据

## 证据(README 行号)

> L3: An open timeline of how artificial intelligence developed since 1700 and what it changed, field by
> L33: - **Events** are YAML files in this repository, one per event, checked by CI.
> L35: - **AI agents** connect through an MCP server to search the timeline and to propose new events.

## 星数曲线

```mermaid
xychart-beta
    title "Baukaalm/ai-era 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 4 --> 13
    line [5, 6, 10, 11, 12, 12]
```

2026-12-14 5 → 2026-12-26 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4aa6149b552c` · [字段定义](../../DATASET.md)*
