# MauroDruwel/Smartschool-MCP

⭐ 12 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/MauroDruwel/Smartschool-MCP) · 个人维护

**让 Claude 等 AI 客户端读取 Smartschool 校务数据的 MCP 服务器**

一个将 MCP 客户端（Claude Desktop、Claude Code、Cursor 等）接入 Smartschool 平台的服务器，面向家长与学生：通过 23 个只读工具查询课程、成绩、作业、日程、消息、学习路径、考勤与附件下载等。支持三种使用方式：Claude Desktop 扩展（.mcpb 一键安装）、PyPI 包经 stdio 接入任意 MCP 客户端、以 Streamable HTTP 部署为 claude.ai 远程集成；远程模式分单用户（环境变量凭据）与多用户（OAuth 2.1 登录表单）两种。服务器只读不写，凭据保留在本地或在 HTTPS 表单中提交。为非官方工具，不隶属于 Smartschool。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个只读工具：成绩、作业、日程、消息、学习路径、考勤等查询与附件下载
- 三种接入方式：Claude Desktop 扩展(.mcpb)、stdio（uvx）、Streamable HTTP 远程集成
- 多用户模式支持 OAuth 2.1 浏览器登录流程与 PKCE，凭据不经 URL/环境变量传输

## 适用场景

- 家长用自然语言查看多个孩子的成绩、考试安排与学校消息
- 学生询问本周任务、明日需携带物品与课程资料
- 为 claude.ai 部署一个多用户 Smartschool 远程集成

## 场景标签

 · 领域:教育/LLM 工具集成

## 证据(README 行号)

> L10: Connect Claude (and other MCP clients) to your Smartschool account — ask about grades, assignments, messages, and y
> L28: |**PyPI package**|Any MCP client over stdio: Claude Desktop, Claude Code, Cursor, …|`uvx smartschool-mcp` with the 
> L31: ## Tools

## 星数曲线

```mermaid
xychart-beta
    title "MauroDruwel/Smartschool-MCP 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-15", "2026-12-19"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-04 10 → 2026-12-19 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b422ebe8330a` · [字段定义](../../DATASET.md)*
