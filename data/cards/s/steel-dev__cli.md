# steel-dev/cli

⭐ 36 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/steel-dev/cli) · 组织维护

**为终端 AI Agent 提供云/自托管浏览器基础设施的 CLI**

Steel CLI 是一个单二进制命令行工具，为 AI Agent（Claude、Cursor、Browser Use 或自建 Agent）提供生产级云浏览器：markdown 优先的网页抓取、最长 24 小时的长时会话、命名配置文件、隐身模式、住宅代理、自动验证码处理与凭据注入。支持云端托管或通过 `steel dev`/Docker 自托管 Steel Browser 栈；提供 `steel describe` 机器可读命令内省、shell 补全，并为 Claude Code、Cursor 等提供可安装技能；支持设备登录与 API key 两种认证方式，二进制每日最多自动更新一次。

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

- markdown 优先抓取输出，面向 token 效率，支持 --json
- 24 小时长时会话、可复用命名 profile、持久化认证上下文
- 住宅代理、隐身模式、自动验证码处理、凭据注入
- 云端托管或自托管（steel dev / Docker），MIT 许可

## 适用场景

- 让 Agent 在终端中抓取页面并获得 markdown 格式内容
- 运行深度研究、异步工作流、过夜任务等长时 Agent 作业
- 为需要登录态的 Agent 保存与注入网站凭据
- 通过 Docker 自托管浏览器栈供 Agent 使用

## 场景标签

`浏览器自动化` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > Browser infrastructure for AI agents, from your terminal.
> L25: - **Cloud or self-hosted.** Fully open source. Use managed infrastructure at steel.dev, or run the Steel Browser st

## 星数曲线

```mermaid
xychart-beta
    title "steel-dev/cli 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 32 --> 37
    line [33, 34, 36, 36]
```

2026-11-27 33 → 2026-12-26 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e8f232273e6a` · [字段定义](../../DATASET.md)*
