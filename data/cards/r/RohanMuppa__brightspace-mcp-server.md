# RohanMuppa/brightspace-mcp-server

⭐ 69 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/RohanMuppa/brightspace-mcp-server) · [官网](https://www.npmjs.com/package/brightspace-mcp-server) · 个人维护

**让 AI 读取 Brightspace 课程数据的 MCP 服务器**

面向学生的 MCP 服务器，接入学校 D2L Brightspace，使 Claude Desktop、Cursor 等 MCP 客户端能查询成绩、截止日期、作业、公告、课程文件并转录课程视频；提供整课同步到本地文件夹的 CLI，按 Brightspace 文件 ID 增量下载。仅读取，不提交或修改任何内容；密码存入系统凭据存储，登录走学校原有的双因素流程。要求 Node ≥ 22，仅覆盖使用 D2L Brightspace 的学校。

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

- 注册 30+ 个只读工具：成绩、作业、公告、讨论、课表、花名册等
- 整课下载 CLI sync，增量更新并生成含成绩反馈的 feedback.md
- 支持 Kaltura/YouTube 课程视频的字幕获取
- npx setup 引导式配置，可自动写入 Claude Desktop/Cursor 等的 MCP 设置

## 适用场景

- 用自然语言问本周截止事项和各科成绩
- 让 AI 生成学习计划或整学期课程摘要
- 把整门课的课件和附件同步到本地文件夹

## 场景标签

 · 领域:教育/LMS 数据接入

## 证据(README 行号)

> L15: Works with Claude Desktop, Claude Code, Cursor, ChatGPT Desktop, Windsurf, and any other app that supports MCP. It 
> L24:    npx -y brightspace-mcp-server@latest setup

## 星数曲线

```mermaid
xychart-beta
    title "RohanMuppa/brightspace-mcp-server 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-25", "2026-11-29"]
    y-axis "stars" 58 --> 70
    line [59, 60, 61, 62, 59, 64, 65, 67, 68, 69, 69]
```

2026-10-27 59 → 2026-11-29 69（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c4e749adea4c` · [字段定义](../../DATASET.md)*
