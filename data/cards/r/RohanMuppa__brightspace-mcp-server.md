# RohanMuppa/brightspace-mcp-server

⭐ 71 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**让学生通过 AI 助手读取 Brightspace 课程数据的 MCP 服务器**

面向使用 D2L Brightspace 平台学校的 MCP 服务器，将课程、成绩、作业、公告、讨论、日历等内容以 MCP 工具暴露给支持 MCP 的 AI 应用。仅读取数据，不提交、编辑或删除。安装通过 npx 一条命令完成设置，密码存入系统凭据存储；内置十余所学校的自动登录支持，其他 D2L 学校可手动完成登录流程，并区分 macOS 通知、定时同步与按 id 追踪新文件等机制。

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

- 注册约 40 个只读 MCP 工具，覆盖成绩、作业、公告、课程文件、花名册等
- npx 一条命令完成设置并自动写入 Claude Desktop/Cursor 等客户端的 MCP 配置
- 支持 10 所学校的自动登录，其余 D2L 学校可手动补全登录流程
- 提供 sync/schedule 命令行：按 id 增量下载课程文件、每日定时同步、macOS 通知

## 适用场景

- 向 AI 助手询问本周截止任务与各科成绩
- 让助手下载整套课程文件到本地文件夹
- 总结公告与讨论帖、从录课视频获取文字稿
- 把讲义幻灯片交给 AI 转为学习材料

## 场景标签

 · 领域:教育/LMSP 数据接入

## 证据(README 行号)

> L15: Works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any other app that supports MCP. It 
> L113: Every tool the server registers. Each tool's arguments and response fields are in docs/reference/tools.md.

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-06"]
    y-axis "stars" 58 --> 72
    line [59, 64, 65, 67, 68, 69, 70, 71, 71]
```

2026-11-06 59 → 2026-12-06 71（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `86f4036689cd` · [字段定义](../../DATASET.md)*
