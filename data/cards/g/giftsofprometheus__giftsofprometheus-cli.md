# giftsofprometheus/giftsofprometheus-cli

⭐ 14 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/giftsofprometheus/giftsofprometheus-cli) · [官网](https://giftsofprometheus.com/?utm_source=github&utm_medium=repo&utm_campaign=cli) · 组织维护

**俄语 AI 知识目录 CLI：为用户与 AI 代理检索会议演讲与转录**

面向终端与 AI 代理的俄语 AI 知识目录客户端：收录 AI 工程会议演讲的俄语标题、TL;DR、带时间戳章节、讲者档案与完整转录，主题覆盖编码代理、RAG、evals、MCP、代理架构等。提供 CLI（npm 安装，需 Node.js 22.12+）与免安装的远程 MCP 服务器（Streamable HTTP + OAuth）两种接入方式；代理可按任务挑选演讲、读取转录并保存收藏至网站账户，账号与站点通用。转录、收藏与个性化推荐需免费账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI 与远程 MCP 服务器两种接入路径，支持 Claude Code、Codex、Cursor 等
- 仓库内置 skill 与 plugin 安装方式，指导代理何时及如何调用 CLI
- 代理运行时自动输出紧凑 JSON，并以退出码区分机器续做/需人工介入
- 目录含 AI Engineer、智源大会、云栖大会等会议演讲与主题分类表

## 适用场景

- 让 AI 代理按我的任务挑选相关 AI 工程演讲并解读转录
- 在终端直接搜索会议演讲与转录片段
- 为团队沉淀俄语版 AI 开发实践资料与会议日程

## 场景标签

 · 领域:AI 知识聚合/开发者知识库

## 证据(README 行号)

> L5: **Дары Прометея** — мировые знания об ИИ на русском: доклады о разработке с AI-агентами, RAG, evals, MCP и AI-продук
> L7: Этот CLI открывает каталог для терминала и AI-агентов: Claude Code, Codex, Cursor и других. Для ChatGPT, Claude и ре
> L69: В репозитории есть skill: он объясняет агенту, когда и как пользоваться CLI. Поставить его можно через skills:

## 星数曲线

```mermaid
xychart-beta
    title "giftsofprometheus/giftsofprometheus-cli 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-18", "2026-12-31"]
    y-axis "stars" 10 --> 15
    line [11, 12, 14, 14]
```

2026-12-02 11 → 2026-12-31 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `38dcb33ed1cf` · [字段定义](../../DATASET.md)*
