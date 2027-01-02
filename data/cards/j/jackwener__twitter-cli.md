# jackwener/twitter-cli

⭐ 3,134 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/jackwener/twitter-cli) · 个人维护 · 中文 README

**终端内读写 Twitter/X 的 CLI，供人类与 AI agent 使用**

一个终端优先的 Twitter/X 命令行工具，读取部分覆盖 for-you/following 时间线、书签、搜索、推文详情、长文导出 Markdown、列表时间线与用户资料查询；写入部分支持发推、回复、引用、点赞、转推、书签、删除及从 Markdown 发布 X Article。认证采用浏览器 cookie 提取或环境变量，配合 curl_cffi 的 TLS 指纹模拟、queryId 自愈解析与请求抖动。任意数据可导出 YAML/JSON，供脚本与 agent 流水线消费，并内置 SKILL.md 供 agent 安装调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取与写入命令齐全：时间线/书签/搜索/发推/引用/长文发布
- 结构化 YAML/JSON 输出，非 TTY 默认 YAML，面向 agent 管道
- 浏览器 cookie 认证（7 款浏览器）+ TLS 指纹模拟，无需官方 API key
- 附带 SKILL.md，可通过 npx skills 安装给 Claude Code 等 agent

## 适用场景

- 在终端里刷时间线、看书签、搜推文并直接发帖
- 把时间线/搜索结果以 JSON/YAML 喂给自动化脚本
- 让 Claude Code 等 agent 执行常见的 X/Twitter 工作流
- 在远程服务器上通过环境变量 cookie 操作账号

## 场景标签

 · 领域:开发者工具/社交媒体 CLI

## 证据(README 行号)

> L7: A terminal-first Twitter/X CLI for humans and AI agents (Claude Code, Cursor, MCP): read timelines, bookmarks, searc
> L40: - Structured output: export any data as YAML or JSON for scripting and AI agent integration
> L278: twitter-cli ships with a `SKILL.md` so AI agents can execute common X/Twitter workflows.

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/twitter-cli 星数(近 20 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3051 --> 3141
    line [3058, 3063, 3067, 3070, 3072, 3076, 3079, 3084, 3087, 3089, 3094, 3110, 3113, 3117, 3121, 3125, 3129, 3133, 3134, 3134]
```

2026-12-10 3,058 → 2027-01-02 3,134（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `66fbead05b48` · [字段定义](../../DATASET.md)*
