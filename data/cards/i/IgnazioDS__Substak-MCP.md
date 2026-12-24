# IgnazioDS/Substak-MCP

⭐ 11 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/IgnazioDS/Substak-MCP) · 个人维护

**让 Claude/Cursor 等 AI 客户端管理 Substack 的 MCP 服务器**

基于 Model Context Protocol 的 Substack 服务器，注册 29 个工具，分三组：账号工具（草稿创建/更新、发布、定时、预览、图片上传、分区与数据分析）、公开研究工具（RSS、发表物分析、主题研究）、策略工具（选题生成、内容改写、缺口分析、系列规划）。高风险写操作采用服务端确认令牌的两步流程保护。安装方式为 npm 全局安装并配 setup 向导完成浏览器登录；schedule_post 等部分功能依赖逆向接口。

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

- 29 个 MCP 工具覆盖账号管理、公开研究与内容策略三组
- 高风险写操作由服务端确认令牌两步流程保护
- setup 向导通过浏览器登录存储加密会话，非密码存储
- 提供 Claude Desktop/Code、Codex、Cursor、Windsurf 等客户端配置说明

## 适用场景

- 通过对话让 AI 客户端创建、发布和定时 Substack 文章
- 用 AI 研究 Substack 上的公开内容与竞争发表物
- 生成选题、改写内容、优化标题与开头钩子

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  Substack MCP server for AI clients &mdash; draft, publish, schedule, analyze, and research Substack publications fr
> L16: An MCP server for Substack that lets AI clients work with your publication and research public Substack content.
> L127: Use this server in any MCP client that supports a stdio server definition.

## 星数曲线

```mermaid
xychart-beta
    title "IgnazioDS/Substak-MCP 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f7fd1df82213` · [字段定义](../../DATASET.md)*
