# pskoett/pmx-canvas

⭐ 35 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pskoett/pmx-canvas) · [官网](https://www.npmjs.com/package/pmx-canvas) · 个人维护

**人与 AI agent 共用的看板：收集证据并整理成上下文**

一个本地优先的无限画布应用，用户与一个或多个 agent 在同一块板子上实时添加、编辑材料（笔记、文件、网页、图表、代码 diff、图示）。关键机制：钉选卡片选定 agent 可用的材料、结论与来源互相链接、显示 agent 读过什么与改了什么；agent 的产出可作为新卡片放回板子。板子默认存在项目文件夹的 SQLite 文件中，支持快照、备份、导出自包含 HTML；另提供自托管路径实现多人实时共享与登录控制。安装方式为 npx 技能引导、Bun 全局安装或源码构建，通过 MCP 或 Agent Plugins 1.0 插件接入 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 钉选卡片、结论-来源链接、agent 阅读状态可视化
- 通过 MCP 服务器或 Agent Plugins 1.0 标准插件接入 agent
- 板子本地存储于项目文件夹，可导出自包含 HTML 离线分享
- 自托管支持 HTTPS、登录与 viewer/commenter/editor 角色邀请

## 适用场景

- 把散落在对话和文件里的研究材料汇到一块板子上供 agent 使用
- 让 agent 把调研结果放回板子并核对来源
- 团队通过自托管看板实时协作并追踪 agent 的修改

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: PMX Canvas is a shared board where you and your AI agents collect and present
> L46: - **Work with agents.** Ask one or several agents to add material, track
> L101: first board. Otherwise, install a plugin or configure MCP, the protocol agents

## 星数曲线

```mermaid
xychart-beta
    title "pskoett/pmx-canvas 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-03", "2026-12-23", "2026-12-24"]
    y-axis "stars" 31 --> 36
    line [32, 33, 34, 35, 35]
```

2026-11-25 32 → 2026-12-24 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `43c74aaec280` · [字段定义](../../DATASET.md)*
