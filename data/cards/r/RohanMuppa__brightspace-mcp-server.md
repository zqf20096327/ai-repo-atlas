# RohanMuppa/brightspace-mcp-server

⭐ 76 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**面向学生的 Brightspace(D2L) MCP 服务器，让 AI 读取课程信息**

以 MCP 服务器形式实现、供 Claude Desktop/Cursor 等 AI 应用调用的 Brightspace(D2L) 读取接口：提供 32 个只读工具，覆盖课程列表、成绩、截止日期、作业与评分标准、公告、讨论、教学视频转录、课程文件批量下载与增量同步等；并含教师/助教用的作业文件夹与提交查看工具。凭据存于系统密码库，首次提问即完成登录，支持多所高校的自动登录参数与 2FA 批准流程。仅读取，不提交或修改任何数据。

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

- 32 个只读 MCP 工具，覆盖课程、成绩、截止日期、公告、讨论等
- 课程文件批量下载与增量同步（sync 命令）
- 支持 Purdue、SUNY、TU Delft 等多所学校的自动登录参数
- 提供 doctor 诊断命令与可选环境变量配置

## 适用场景

- 让学生通过对话查询近期截止日期与成绩
- 从课件和讲座视频生成学习材料
- 把整门课程文件下载到本地并增量更新
- 教师/助教查看作业提交与反馈

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: It works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any app that supports MCP (a stan
> L84: Your AI picks from 32 tools. You never call them yourself. Every argument is in docs/reference/tools.md.

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-25"]
    y-axis "stars" 68 --> 77
    line [69, 70, 71, 72, 74, 75, 76]
```

2026-11-26 69 → 2026-12-25 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ada09735fe10` · [字段定义](../../DATASET.md)*
