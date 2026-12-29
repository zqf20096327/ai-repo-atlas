# pskoett/pmx-canvas

⭐ 36 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/pskoett/pmx-canvas) · [官网](https://www.npmjs.com/package/pmx-canvas) · 个人维护

**供人类与 AI agent 共用的证据收集与上下文策展画板**

一个本地优先的无限画布应用，用户与 agent 在同一块板上收集笔记、文件、网页、图表、代码 diff 等材料；通过置顶卡片、结论-来源链接、已读追踪等机制把材料策展为 agent 的上下文，agent 可将结果写回画板。数据存于项目文件夹的 SQLite 文件，支持 HTML 离线导出、快照备份、自托管共享与 Docker 部署；通过 Agent Plugins 标准插件或 MCP 接入 agent，无多用户账户的本地工作台。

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

## 能力要点

- 人与 agent 实时共编辑同一画板，可置顶卡片作为 agent 上下文
- 结论与来源链接关联，源变更时提示需复查的依赖卡片
- 通过 Agent Plugins 1.0 标准插件或 MCP 配置接入 agent 客户端
- 本地数据存于项目文件夹，支持自托管共享与离线 HTML 导出

## 适用场景

- 把分散在会话与文件里的研究证据集中到一块板上供 agent 引用
- 让 agent 把调查结果写回画板，人工复核后继续推进
- 团队通过自托管实例共享一块实时画板协作

## 场景标签

`Agent 记忆` `知识库管理` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L101: first board. Otherwise, install a plugin or configure MCP, the protocol agents
> L130: Without a plugin, add a server to your agent's MCP settings with command
> L63: Install Node.js (LTS), which includes npm and `npx`.

## 星数曲线

```mermaid
xychart-beta
    title "pskoett/pmx-canvas 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-23", "2026-12-28", "2026-12-29"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-30 33 → 2026-12-29 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c86b346fd7db` · [字段定义](../../DATASET.md)*
