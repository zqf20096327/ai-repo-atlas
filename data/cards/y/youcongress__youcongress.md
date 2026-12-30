# youcongress/youcongress

⭐ 20 · Elixir · MIT · 推送 2026-12-29 · [GitHub](https://github.com/youcongress/youcongress) · [官网](https://youcongress.org) · 个人维护

**开源 AI 治理引言数据库，带委托投票参与层**

非营利开源平台，收录带出处（作者、来源、日期、链接）的引言、政策提案与主张，初始聚焦 AI 治理。每条链接带立场标注（支持/弃权/反对）并分别记录来源保真度、相关性与立场的核验历史；提供 CSV 数据集下载、公共 MCP 端点与 API key。参与层支持直接投票与通过私人 Council 列表的委托投票（不链式传递）。技术栈为 Elixir/Phoenix + PostgreSQL，含 RSS 订阅与 Playwright 浏览器测试套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带出处与立场标注的引言/主张记录，含分层核验历史
- 公共 MCP 端点与 Scoped API key 支持认证贡献
- Council 列表式 liquid democracy 委托投票，直接投票优先
- 多粒度 RSS 订阅（作者/大厅/声明/全站）

## 适用场景

- 追踪 AI 治理相关人物言论的原始出处与立场
- 在议题上进行直接投票或委托给可信名单
- 通过 MCP 端点或 CSV 将数据接入自己的工具

## 场景标签

 · 领域:AI 治理/公民参与平台

## 证据(README 行号)

> L3: YouCongress.org is a non-profit, open-source platform for sourced quotes, policy proposals, and claims, with an init
> L9: - Download the CSV dataset.
> L10: - Use the public MCP endpoint with the tool documentation. Scoped API keys enable authenticated contributions.

## 星数曲线

```mermaid
xychart-beta
    title "youcongress/youcongress 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-23", "2026-12-28", "2026-12-30"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-01 18 → 2026-12-30 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 low · 依据 README sha `42a39eb10052` · [字段定义](../../DATASET.md)*
