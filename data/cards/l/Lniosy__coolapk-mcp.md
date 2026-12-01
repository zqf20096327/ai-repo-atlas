# Lniosy/coolapk-mcp

⭐ 51 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/Lniosy/coolapk-mcp) · 个人维护 · 中文 README

**把酷安社区接进 Cursor/Claude 的 MCP Server 与 CLI**

将酷安社区封装为 MCP Server 与 CLI 两 种形态，供 AI 编程助手检索社区内容：帖子/用户/应用/话题搜索、帖子详情与评论、用户资料、首页动态、话题浏览，登录后支持点赞/回复/关注等交互操作。输出经 Pydantic 精简序列化以节省 AI 上下文 token，并提供 Claude Code Skill 形式。已知限制：详情接口在新版风控下部分环境返回验证码错误，交互操作需 Cookie 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP Server + CLI 双形态，CLI 输出紧凑 JSON 适合 AI 解析
- 注册 6 个 MCP Tools 覆盖搜索/详情/资料/动态/话题
- 交互操作（点赞/回复/关注）需 Cookie 登录
- Pydantic 精简序列化，输出体积约为原始响应的约 10%

## 适用场景

- 在 Cursor 里直接搜索酷安的摄影、数码、羊毛帖拉进上下文
- 用 CLI/Agent Skill 在脚本管道里检索酷安内容
- 淘二手机时让 AI 助手盯二手区的性价比机型

## 场景标签

 · 领域:AI 工具/社区数据接入

## 证据(README 行号)

> L23: `coolapk-mcp` 把酷安社区做成 **MCP Server + CLI**，让 AI 编程助手能：
> L46: 1. **MCP Server**（推荐接 Cursor / Claude Desktop）
> L91: 项目内置 `.claude/skills/coolapk.md`，clone 进工作目录后 Claude Code 可直接当 skill 用；CLI 无协议开销，输出更紧凑。

## 星数曲线

```mermaid
xychart-beta
    title "Lniosy/coolapk-mcp 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-12-01"]
    y-axis "stars" 36 --> 52
    line [40, 43, 44, 37, 45, 46, 47, 48, 50, 51, 51]
```

2026-10-29 40 → 2026-12-01 51（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `63cbdd592b5b` · [字段定义](../../DATASET.md)*
