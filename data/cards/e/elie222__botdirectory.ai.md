# elie222/botdirectory.ai

⭐ 381 · Astro · MIT · 推送 2026-12-15 · [GitHub](https://github.com/elie222/botdirectory.ai) · [官网](https://botdirectory.ai) · 组织维护

**面向 agent 用户的定时机器人提示词社区目录站**

社区维护的 agent 提示词目录：每个 bot 是 bots/ 目录下的一个 markdown 文件，用户复制提示词粘贴到自己的 agent，即可将其配置为定时机器人（邮件分诊、每日简报、SEO 修复、流失预警等）。收录流程为 fork 仓库提交 PR 并经 CI 校验，或通过 X 上 @botdirectoryai 由 bot 代开 PR；提供 Grok Bot 官方分享链接标注。站点用 Astro/TypeScript/pnpm 构建，配套公开 REST API 与托管 MCP 服务器（读操作免 key，写操作需账号）。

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

- bot 即一个 markdown 文件，PR 合并经 CI 校验后自动上线
- 公开 REST API 支持搜索、分页、cursor 增量同步与整站镜像 feed
- 托管 MCP 服务器提供 search_bots/submit_bot 等读写工具
- Agent Plugins bundle（plugin.json/mcp.json/SKILL.md）随仓库提供

## 适用场景

- 查找可直接粘贴到 Grok Bot 等 agent 的定时任务提示词
- 为自己的 agent 编写 bot 提示词并提交收录
- 通过 API 或 MCP 将目录数据接入自己的工具链

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L3: A community-maintained directory of ready-to-use agent prompts for Grok Bot,
> L14: A bot is one markdown file in `bots/`:
> L16: ```markdown

## 星数曲线

```mermaid
xychart-beta
    title "elie222/botdirectory.ai 星数(近 24 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 313 --> 387
    line [319, 322, 324, 327, 330, 333, 335, 336, 339, 340, 343, 344, 345, 349, 351, 355, 359, 360, 370, 376, 377, 378, 379, 381]
```

2026-11-17 319 → 2026-12-16 381（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `875c451c03c6` · [字段定义](../../DATASET.md)*
