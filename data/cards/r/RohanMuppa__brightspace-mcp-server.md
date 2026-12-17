# RohanMuppa/brightspace-mcp-server

⭐ 75 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**面向学生的 Brightspace 只读 MCP 服务器：让 AI 查课程、作业与成绩**

以 MCP 服务器形式接入 D2L Brightspace 的只读工具集，提供 30 余个工具覆盖课程列表、成绩、截止日期、公告、讨论、课程内容搜索、视频转录、文件下载与作业提交/反馈（教师端）等读取操作，明确不做提交、编辑或删除。凭密码登录，凭据存于系统密码库；支持增量同步整门课程到本地文件夹。以 npm 包分发，需 Node.js 22+，可由支持 MCP 的 AI 应用自动安装。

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

- 30+ 只读工具：课程、成绩、截止日期、公告、讨论、课程搜索、视频转录
- 整门课程增量下载到本地（仅取新增/变更文件）
- 截止日期导出为 Apple/Google/Outlook 日历文件
- 凭据存系统密码库，对 Brightspace 仅只读

## 适用场景

- 让 AI 助手汇总近 7 天各课程的截止任务
- 根据当前成绩和评分规则分析期末需要多少分
- 把课程讲义、幻灯片与视频转录做成复习材料
- 把未完成的作业截止日期加入日历提醒

## 场景标签

 · 领域:教育/LLM 工具集成

## 证据(README 行号)

> L7: Ask your AI about your classes. It reads Brightspace for you. Never open Brightspace to hunt for a due date again.
> L19: It works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any app that supports MCP (a stan
> L84: Your AI picks the right tool. You never call them yourself. Every argument is in docs/reference/tools.md.

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-17"]
    y-axis "stars" 66 --> 76
    line [67, 68, 69, 70, 71, 72, 74, 75, 75]
```

2026-11-18 67 → 2026-12-17 75（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3585a59d71aa` · [字段定义](../../DATASET.md)*
