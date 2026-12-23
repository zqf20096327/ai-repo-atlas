# RohanMuppa/brightspace-mcp-server

⭐ 75 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**面向学生的 Brightspace (D2L) MCP 服务器：让 AI 读取课程信息**

以 MCP 服务器形式接入 D2L Brightspace 平台，向 Claude Desktop、Claude Code、Cursor 等 MCP 客户端暴露 30 余个只读工具：查询课程、成绩、截止日期、作业与评分标准、公告、讨论、教学大纲、课程视频转录、课件文件下载与增量同步等，另提供教师/TA 用 submissions 工具。仅读取不提交、编辑或删除。通过 npx 安装运行，需 Node.js 22+；密码存于系统密码库，支持多所高校自动登录与导出日历文件。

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

- 30+ 个只读 MCP 工具覆盖课程、成绩、作业、公告、讨论与文件
- 整课文件下载与增量同步（只拉取新增内容）
- 截止日期导出为 Apple/Google/Outlook 日历文件
- 10 所高校自动登录，其他 D2L 学校手动填地址

## 适用场景

- 向 AI 询问近期各门课的截止日期并纳入周计划
- 让 AI 根据成绩计算期末考需要多少分
- 从课程视频与课件生成复习资料
- 把整门课的文件同步到本地文件夹

## 场景标签

`AI 助手` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L19: It works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any app that supports MCP (a stan

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-23"]
    y-axis "stars" 67 --> 76
    line [68, 69, 70, 71, 72, 74, 75, 75]
```

2026-11-24 68 → 2026-12-23 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ad995e696c66` · [字段定义](../../DATASET.md)*
