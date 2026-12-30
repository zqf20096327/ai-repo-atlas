# Cashara-io/cupel

⭐ 15 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/Cashara-io/cupel) · [官网](https://www.buildpaperless.com.au/eunomia) · 组织维护

**自托管的 AI 应用共享记忆库，供多个 AI 应用经 MCP/REST 检索**

自托管的开源服务（MIT），把人物、事实、决策与文档存入可共享的记忆空间（vault），供 ChatGPT、Claude、Claude Code、Codex 等已在使用中的 AI 应用通过 MCP 或 REST 查询与写入。提供语义/关键词/图谱检索、个人与共享空间权限体系、文件上传与 GitHub/Slack/Notion/Gmail 等数据源接入、审计日志、OIDC 单点登录与加密备份。AI 模型为可选配置，不配置时检索基于文本与链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 AI 应用共享同一记忆，经 MCP 或 REST 读写
- 语义/关键词/图谱三种检索方式
- 个人/共享空间与组织间数据库隔离的权限体系
- 内置 GitHub、Slack、Notion、Gmail 等数据源导入

## 适用场景

- 让多个 AI 应用共享同一份人物与项目记忆
- 团队共享空间中沉淀项目决策供 agent 检索
- 把 GitHub/Slack/Notion 等已有数据接入 AI 应用可查的记忆库

## 场景标签

`Agent 记忆` `知识图谱` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Shared memory for the AI apps you already use.**
> L19: you host and own, and lets ChatGPT, Claude, Claude Code, Codex and other AI apps
> L248: **You don't need one.** Connected AI apps use their own model to read and write

## 星数曲线

```mermaid
xychart-beta
    title "Cashara-io/cupel 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `539690a9c598` · [字段定义](../../DATASET.md)*
