# Michaelzhao9/cms-harness

⭐ 80 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Michaelzhao9/cms-harness) · 个人维护 · 中文 README

**单二进制自托管 CMS/后端环境：AI 搭建草稿，人工审核发布**

用 Rust 编写的单个约 13 MB 二进制程序，可在一台服务器上托管多个独立系统（各自的数据、后端、前端与人员），数据存于 SQLite 文件。核心流程：前端项目按原样接入，AI 读取其 fetch 请求与表单后在 _server/ 下生成路由、JS 函数、SQL 迁移与 interface.md，全部以草稿形式运行，发布需人工确认；发布前由 check_system 做一致性校验。内置 MCP server 供外部 agent 调用工具（wrap_project、read_front_end 等）。无模型时后台与 API 仍可用，仅无聊天功能。面向为客户交付系统的开发者/工作室及自托管数据的学校、小机构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 读取前端请求生成 routes.json、JS 函数、SQL 迁移与 interface.md，草稿可预览运行
- 内置 MCP server，提供 wrap_project/read_front_end/check_system 等工具供 agent 调用
- 草稿/发布机制：发布前校验迁移与接口文档，数据先备份，发布失败则整体不生效
- 单二进制多系统隔离，支持 Let's Encrypt 自动 HTTPS、子域名表面与 Postgres/MySQL 外挂数据表

## 适用场景

- 为客户搭建可交接的网站后端与后台，交接后客户通过对话自行修改
- 已有前端项目的开发者让 AI 自动补齐 API、数据库与后台
- 学校/小企业自托管数据，管理内容与表单
- 为小程序和 App 提供与页面共用的 token 登录 API

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L43: A front end is only half of a web product. The other half is writing the API, setting up the database, doing sign-i
> L117: - 🔌 **A front end comes in untouched; the back end grows to fit it.** Upload a project's zip (or have your agent c
> L13:  MCP server built in

## 星数曲线

```mermaid
xychart-beta
    title "Michaelzhao9/cms-harness 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2 --> 87
    line [9, 25, 37, 51, 64, 80]
```

2026-12-02 9 → 2026-12-07 80（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `549765d4442e` · [字段定义](../../DATASET.md)*
