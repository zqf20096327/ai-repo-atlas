# Michaelzhao9/cms-harness

⭐ 192 · Rust · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Michaelzhao9/cms-harness) · 个人维护 · 中文 README

**单二进制自托管应用环境：AI 搭建草稿，人工确认发布**

一个约 13 MB 的 Rust 单二进制程序，承载任意多个独立系统（各自的数据、后端、前端与用户），数据存于 SQLite 文件，无需 Node、Redis 或构建步骤。AI 读取前端项目所调用的接口，生成 routes.json、迁移 SQL、函数与管理页面作为草稿；发布前经 check_system 检查，草稿仅在预览的临时数据副本上运行。无模型时管理与 API 仍可工作，只是没有聊天。面向为客户交付系统的开发者/工作室及自托管的学校与小机构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP server，可连接外部 agent 调用工具
- AI 读取前端 fetch/表单自动生成后端（路由、迁移、函数、接口文档）
- 草稿-发布机制：未经确认不上线，迁移失败自动回滚并先备份数据
- 单二进制内多系统隔离，支持 Postgres/MySQL 作为系统数据存放

## 适用场景

- 为客户的 web 项目快速补齐 API、数据库与管理后台
- 交付后由客户通过对话自行修改系统
- 学校或小机构在自有服务器上运行数据不外流的应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L43: A front end is only half of a web product. The other half is writing the API, setting up the database, doing sign-i
> L94: The chat model can come from the environment instead of Settings: `LLM_PROVIDER` (`anthropic` or `openai`), `LLM_AP
> L117: - 🔌 **A front end comes in untouched; the back end grows to fit it.** Upload a project's zip (or have your agent c

## 星数曲线

```mermaid
xychart-beta
    title "Michaelzhao9/cms-harness 星数(近 14 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 0 --> 210
    line [9, 25, 37, 51, 64, 80, 99, 128, 131, 137, 147, 156, 175, 192]
```

2026-12-02 9 → 2026-12-17 192（+183）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `34f48539ccdc` · [字段定义](../../DATASET.md)*
