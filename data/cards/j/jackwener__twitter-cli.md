# jackwener/twitter-cli

⭐ 3,089 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/jackwener/twitter-cli) · 个人维护 · 中文 README

**面向人类与 AI agent 的 Twitter/X 终端命令行工具**

以终端为入口的 Twitter/X 命令行工具，读取功能覆盖时间线、书签、搜索、文章、列表与用户资料，写入功能支持发推、回复、引用、点赞、转发与文章发布。认证不依赖官方 API key，通过浏览器 cookie 提取或环境变量完成，并使用 curl_cffi 做 TLS 指纹模拟与请求抖动来降低风控风险。输出为富表格或 YAML/JSON 结构化数据，可被脚本与 AI agent 管道直接消费；附带 SKILL.md 供 agent 安装为技能。限制方面：长推文与文章发布需 X Premium，代理与低频使用被列为防封建议。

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

- 无需 API key，通过浏览器 cookie（Arc/Chrome/Edge/Firefox/Brave/Vivaldi/Zen）认证
- 结构化 YAML/JSON 输出，非 TTY 时默认 YAML，面向脚本与 agent 集成
- TLS 指纹模拟、x-client-transaction-id 生成与 queryId 自愈解析
- 附带 SKILL.md，可通过 npx skills 安装为 Claude Code 等 agent 的技能

## 适用场景

- 在终端里浏览时间线、书签并搜索推文
- 让 AI agent 通过 CLI 读取推文数据并执行发推等操作
- 用脚本批量导出推文数据为 YAML/JSON 做后续处理

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7: A terminal-first Twitter/X CLI for humans and AI agents (Claude Code, Cursor, MCP): read timelines, bookmarks, searc
> L40: - Structured output: export any data as YAML or JSON for scripting and AI agent integration
> L278: twitter-cli ships with a `SKILL.md` so AI agents can execute common X/Twitter workflows.

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/twitter-cli 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3055 --> 3092
    line [3058, 3063, 3067, 3070, 3072, 3076, 3079, 3084, 3087, 3089]
```

2026-12-10 3,058 → 2026-12-20 3,089（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ef22196ef48e` · [字段定义](../../DATASET.md)*
