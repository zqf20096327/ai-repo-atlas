# shiyue1250/nuttle

⭐ 14 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/shiyue1250/nuttle) · [官网](https://nuttle.dev/en/) · 个人维护 · 中文 README

**本地优先的上下文收集与任务执行桌面应用，通过 MCP 接入 AI**

Tauri 桌面应用：收集用户浏览、群聊、视频、邮件与本地文件，构建本地可检索资料库；内置 Bot 将请求拆解为清单并逐项执行，产出带原文引用的输出，无法匹配的引用会被丢弃。应用以本地 MCP 服务器（streamable HTTP，仅 localhost）暴露工具，供 Claude Code、Codex、Cursor 等客户端接入；支持手机配对批准、加密同步与最多三人的团队协作。桌面应用 AGPL-3.0 开源，移动端与服务器不开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器（127.0.0.1:8787），可接入 Claude Code/Codex/Cursor 等客户端
- 输出带原文引用溯源，无法匹配的引用自动丢弃
- 语音转文字可在本地模型上运行，核心应用无需登录
- docker 方式以 stdio 提供无窗口、无抓取的 MCP 服务

## 适用场景

- 把群聊里的需求和反馈整理成项目任务清单
- 让 AI 总结我读过的帖子评论区并归类为功能需求
- 手机上批准 AI 执行步骤并查看结果
- 自建站点的数据通过映射卡片接入资料库

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10:  shiyue1250/nuttle MCP server Listed on mcpservers.org
> L43: Nuttle runs a local MCP server (streamable HTTP, localhost only) while the app is open:
> L41: ## Use it with Claude Code or any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "shiyue1250/nuttle 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-27", "2026-12-29"]
    y-axis "stars" 10 --> 15
    line [11, 14, 12, 14, 14]
```

2026-12-16 11 → 2026-12-29 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `5b009e9da6dd` · [字段定义](../../DATASET.md)*
