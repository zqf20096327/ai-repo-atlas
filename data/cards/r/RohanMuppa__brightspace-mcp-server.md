# RohanMuppa/brightspace-mcp-server

⭐ 71 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**让学生用 AI 读取 Brightspace 课程的 MCP 服务器**

面向使用 D2L Brightspace 的学生的 MCP 服务器：将课程、成绩、截止日期、作业、公告、讨论、课程文件与录像转录等以 MCP 工具形式暴露给 Claude Desktop、Claude Code、Cursor、ChatGPT Desktop、Windsurf 等客户端。只读取数据，不提交、编辑或删除任何内容。提供 npx 一键 setup，密码存入系统密码存储而非文件；内置 Purdue、SUNY 等 11 所学校的自动登录适配，其他 D2L 学校可手工粘贴地址。另提供按模块下载整个课程文件的 sync/schedule CLI。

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

- 注册 30+ 个只读 MCP 工具（成绩/作业/公告/讨论/日历/花名册等）
- 内置 Purdue、SUNY、TU Delft 等 11 所学校的自动登录与 2FA 处理
- npx setup 自动配置多个 AI 客户端，密码存入 Keychain/Credential Manager
- sync 命令按模块下载课程文件，带 manifest 增量更新与 300 文件/5GB 上限

## 适用场景

- 向 AI 提问本周截止任务和各科成绩
- 让 AI 总结公告与讨论帖、生成学习计划
- 把课程讲义与 PDF 批量下载到本地文件夹
- 教师/助教查询学生提交情况（需相应权限）

## 场景标签

 · 领域:教育工具/LLM 基础设施

## 证据(README 行号)

> L15: Works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any other app that supports MCP. It 
> L120: Every tool the server registers. Each tool's arguments and response fields are in docs/reference/tools.md.

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 58 --> 72
    line [59, 64, 65, 67, 68, 69, 70, 71, 71]
```

2026-11-07 59 → 2026-12-07 71（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e5a31388690c` · [字段定义](../../DATASET.md)*
