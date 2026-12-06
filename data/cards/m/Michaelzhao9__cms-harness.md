# Michaelzhao9/cms-harness

⭐ 64 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Michaelzhao9/cms-harness) · 个人维护 · 中文 README

**让 AI 搭建、由人发布的单文件自托管应用后端环境**

一个约 13 MB 的 Rust 单二进制程序，同时充当 Web 产品的后端与后台管理：上传前端项目后，AI 读取其请求的接口并生成路由、SQL 迁移与函数（存于 _server/），发布前经 check_system 校验且一切以草稿存在。内置 SQLite 数据、账号权限、后台表格页、全文搜索与通知推送，支持多系统隔离与 Figma 式页面画布编辑。面向为客户交付系统的开发者与工作室，以及自托管数据的学校与小型组织；无模型时管理与 API 仍可用，仅无对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 内置，agent 可调用 wrap_project、read_front_end、check_system 等工具
- 上传前端 zip 后 AI 自动生成 _server/ 下的路由、迁移与函数
- 草稿-发布机制：一切改动发布前为草稿，草稿后端在预览中以数据副本运行
- 多系统单程序共存，各系统数据、人员与子域名相互隔离

## 适用场景

- 为客户快速搭建并交付带后台管理的 Web 系统
- 交付后让客户用自然语言让 AI 修改页面与后台
- 学校或小公司在自己服务器上运行数据自留的应用

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L1: CMS Harness: say what you need, the AI builds it as drafts, you publish.
> L94: The chat model can come from the environment instead of Settings: `LLM_PROVIDER` (`anthropic` or `openai`), `LLM_AP
> L115: - 🔌 **A front end comes in untouched; the back end grows to fit it.** Upload a project's zip (or have your agent c

## 星数曲线

```mermaid
xychart-beta
    title "Michaelzhao9/cms-harness 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 4 --> 69
    line [9, 25, 37, 51, 64]
```

2026-12-02 9 → 2026-12-06 64（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `b8e9723eaf0d` · [字段定义](../../DATASET.md)*
