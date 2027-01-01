# akowynia/vane-community

⭐ 22 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/akowynia/vane-community) · [官网](https://lowcyai.pl/vane-community-architektura-i-wdrozenie-prywatnego-silnika-odpowiedzi-ai/) · 个人维护

**自托管隐私优先 AI 问答搜索引擎，带引用来源**

基于 Vane v1.12.2 的社区独立分支，运行在自有硬件上的 AI 问答引擎，结合网络检索（SearXNG）与本地/云端 LLM 生成带引用来源的回答。支持三种搜索模式、网页/讨论/学术来源选择、文件上传问答、图片视频搜索、多用户权限控制、Waypoints 持久化空间、Scratchpad 工作区及 AI 演示文稿生成。提供 Docker、桌面应用（Beta）与源码三种部署方式，还可作为 MCP Server 接入 Claude Desktop/Cursor。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持本地 LLM（Ollama）与 OpenAI、Anthropic Claude、Gemini、Groq 等云服务商混搭
- SearXNG 驱动的网页搜索、图片视频搜索与限定域名搜索
- 多用户账户、角色权限与 token 配额管理
- 可独立运行为 MCP Server，供 Claude Desktop/Cursor 等外部助手调用

## 适用场景

- 在自己服务器上部署不经过第三方的私有 AI 搜索问答
- 团队内部多用户共用一个带权限控制的问答引擎
- 把搜索问答能力接入 Claude Desktop 或 Cursor 作为 MCP 工具
- 上传 PDF 等文档并就其内容提问

## 场景标签

`语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8: Vane-Community is a **privacy-focused AI answering engine** that runs entirely on your own hardware. It combines kno
> L20: ⚡ **Smart search modes** - Choose Speed Mode when you need quick answers, Balanced Mode for everyday searches, or Q
> L117: You can also run Vane as a dedicated, standalone **MCP Server** for Claude Desktop, Cursor, or any external AI ass

## 星数曲线

```mermaid
xychart-beta
    title "akowynia/vane-community 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 25
    line [24, 21, 22, 21, 20, 21, 22, 22]
```

2026-12-03 24 → 2027-01-01 22（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ea508a9e6986` · [字段定义](../../DATASET.md)*
