# 6figr-com/jobgpt-mcp-server

⭐ 28 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/6figr-com/jobgpt-mcp-server) · [官网](https://6figr.com/jobgpt-ai) · 组织维护

**JobGPT 的 MCP 服务器：从 AI 客户端搜索/自动投递职位、生成简历**

JobGPT 平台的官方 MCP 服务器，将 AI 客户端接入 34 个工具，覆盖职位搜索、自动投递、简历定制生成、申请追踪与招聘者联系邮件发送。支持两种接入方式：浏览器 OAuth 登录（Claude Desktop、Claude Code、Codex CLI、ChatGPT Web）或 API key（ChatGPT Desktop、Cursor、Windsurf、Cline、Continue 及手动配置）；也可在本地以 Node.js 18+ 运行。部分操作（自动投递、简历生成）消耗 6figr 平台的积分额度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个 MCP 工具覆盖职位搜索、自动投递、简历生成、申请追踪、招聘者外联
- 浏览器 OAuth 登录接入，无需 API key 与 JSON 配置
- 支持按职位定制简历生成并计算简历-职位匹配分数
- 从 LinkedIn、Greenhouse、Lever、Workday 等 URL 导入职位

## 适用场景

- 让 AI 助手按职位/薪资/远程条件搜索并自动投递岗位
- 针对特定公司申请生成定制简历并获取匹配分数
- 通过对话查询申请统计与追踪各状态申请
- 查找职位相关招聘者并起草发送外联邮件

## 场景标签

 · 领域:职业/求职工具

## 证据(README 行号)

> L3: The official MCP server for JobGPT — auto apply & search jobs, generate and manage custom tailored resumes, and trac
> L20: The MCP server connects your AI assistant to the full JobGPT platform — 34 tools covering job search, applications,
> L170: If you prefer to run the server on your machine (requires Node.js 18+):

## 星数曲线

```mermaid
xychart-beta
    title "6figr-com/jobgpt-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-15", "2026-12-22"]
    y-axis "stars" 26 --> 29
    line [27, 28, 28]
```

2026-11-23 27 → 2026-12-22 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `44bbb1aa15f6` · [字段定义](../../DATASET.md)*
