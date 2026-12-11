# RohanMuppa/brightspace-mcp-server

⭐ 74 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**让学生用自然语言查询 Brightspace 课程信息的 MCP 服务器**

连接 D2L Brightspace 教学平台的 MCP 服务器，向支持 MCP 的 AI 应用暴露只读工具：课程列表、成绩、截止日期、公告、讨论、课件文件、视频转录等 34 个工具，另含教师/TA 查看提交的文件夹类工具。登录凭据存于系统密码库，首次提问触发 OAuth 类登录，部分学校提供自动登录旗标。需要 Node.js 22+，通过 npx 运行或 setup 命令配置；仅读取，不提交、编辑或删除平台内容。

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

- 34 个只读 MCP 工具，覆盖成绩、截止日期、公告、课件、讨论、视频转录
- 支持 Claude Desktop、Claude Code、Cursor、ChatGPT Desktop、Windsurf 等任意 MCP 客户端
- 密码存于系统密码库，不落盘为文件
- CLI 支持整课下载（增量同步）与 doctor 自检

## 适用场景

- 用一句话查询本周截止日期和各科成绩
- 让 AI 搜索课件、大纲和讲课视频转录
- 把整门课程文件下载到本地文件夹
- 教师/TA 通过对话查看学生提交与反馈

## 场景标签

`AI 助手` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L17: It works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any app that supports MCP (a stan
> L80: Your AI picks the right tool. You never call them yourself. Every argument is in docs/reference/tools.md.

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 64 --> 75
    line [65, 67, 68, 69, 70, 71, 72, 74, 74]
```

2026-11-12 65 → 2026-12-11 74（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9d2c0fb63374` · [字段定义](../../DATASET.md)*
