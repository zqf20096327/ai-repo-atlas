# RohanMuppa/brightspace-mcp-server

⭐ 70 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**面向学生的 Brightspace MCP 服务器：让 AI 助手读取课程、成绩与作业**

实现 D2L Brightspace 的 MCP 服务器，通过 npx 安装并运行 setup 命令完成学校地址、账号与双因素配置，密码存入系统凭据存储。注册约 30 个只读工具，覆盖课程、成绩、作业与评分标准、公告、讨论、课程内容与文件下载、Kaltura/YouTube 视频字幕、日历与人员名单等；另提供整课文件同步 CLI（增量下载、清单与锁机制、300 文件/5 GB 上限、目录保护规则）。支持 9 所学校的一键登录参数，其他 D2L 学校可手动粘贴地址。仅读取数据，不提交、编辑或删除任何内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注册约 30 个只读 MCP 工具，覆盖成绩、作业、公告、课程内容、视频字幕等
- npx setup 命令自动连接 Claude Desktop/Cursor/Codex 等客户端，密码存入系统凭据存储
- 整课文件同步 CLI：增量下载、每日定时、macOS 通知与目录安全规则
- 内置 Purdue、SUNY、McGill 等 9 所学校的自动登录支持

## 适用场景

- 问 AI 助手本周到期作业与成绩情况
- 让助手把整门课程的课件与 PDF 下载到本地文件夹
- 从课堂录像字幕里查询教授讲过的内容
- 生成每周学习计划与一周概要简报

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: Works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any other app that supports MCP. It 
> L24:    npx -y brightspace-mcp-server@latest setup
> L114: - **Courses and grades:** `get_my_courses`, `get_my_grades`, `get_upcoming_due_dates`, `get_calendar_events`

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 11 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-02"]
    y-axis "stars" 58 --> 71
    line [60, 61, 62, 59, 64, 65, 67, 68, 69, 70, 70]
```

2026-10-30 60 → 2026-12-02 70（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `89156a312976` · [字段定义](../../DATASET.md)*
