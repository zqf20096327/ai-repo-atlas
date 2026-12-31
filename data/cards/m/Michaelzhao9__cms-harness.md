# Michaelzhao9/cms-harness

⭐ 327 · Rust · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/Michaelzhao9/cms-harness) · 个人维护 · 中文 README

**让 AI 搭建、由人发布的单文件自托管应用/CMS 环境**

约 13 MB 的单一 Rust 二进制，同时充当 Web 产品的后端与后台：前端项目原样接入（zip 上传或 agent 调用 wrap_project），AI 读取前端发请求（read_front_end）后在 _server/ 下生成路由、SQL 迁移与函数，草稿在预览的临时数据副本上运行，发布需经检查（check_system）与人工确认。数据默认存 SQLite，也可接外部 Postgres/MySQL；内置 MCP server 与内建后台表格页，每个表格可检索、编辑、撤销。无 Node、Redis 或构建步骤，支持 Docker、二进制下载与源码构建（Rust 1.98+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制约 13 MB，多系统共存且数据互不共享
- AI 读取前端请求自动生长出 _server/ 后端（routes.json、migrations、_fn/*.js、interface.md）
- 草稿-发布机制：预览在临时数据副本上运行，发布需人工确认，迁移不可行则不出
- 内置 MCP server，agent 可直接调用 wrap_project、read_front_end、check_system 等工具

## 适用场景

- 给客户交付网站/系统，交付后客户用自然语言让 AI 改动再自己发布
- 学校/小企业在自己服务器上运行，数据留在本地
- 已有前端但缺后端：让 AI 按现有接口生成 API 与数据表
- 小程序/App 需要同一套后端接口（token 登录、任意形状路由）

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6:  No back end to write, no admin to build. Data in plain SQLite files. No Node, no Redis, no build step.
> L43: A front end is only half of a web product. The other half is writing the API, setting up the database, doing sign-i
> L94: The chat model can come from the environment instead of Settings: `LLM_PROVIDER` (`anthropic` or `openai`), `LLM_AP

## 星数曲线

```mermaid
xychart-beta
    title "Michaelzhao9/cms-harness 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 358
    line [9, 25, 37, 51, 64, 80, 99, 128, 131, 137, 147, 156, 175, 192, 208, 219, 241, 262, 279, 297, 315, 326, 327, 327]
```

2026-12-02 9 → 2026-12-31 327（+318）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `72216185c623` · [字段定义](../../DATASET.md)*
