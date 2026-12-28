# Mereithhh/vanblog

⭐ 3,583 · TypeScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**自托管 AI-native 博客与 headless CMS，供个人建站写作**

自托管博客与无头 CMS 系统：支持 Markdown/富文本编辑、实时预览、版本历史、评论管理、15 个主题与 12 个内置插件，可切换纯 headless 模式通过 API 对外提供文章。AI 相关机制包括编辑器内选中段落生成/翻译改写并逐行对比草稿、内置 VanBlog Agent（默认修改前询问）、通过 MCP 接入外部客户端（提供 50 个工具）、公开文章输出 Markdown 版本与 /llms.txt。新站点可用单 Docker 容器加 SQLite 运行，已有 MongoDB 站点可保留原数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编辑器内 AI 改写并逐行对比，支持接受与撤销
- 内置 VanBlog Agent 管理文章标签与评论，修改前默认询问
- 提供 MCP 服务端（50 个工具），可接入 Claude Code/Cursor/Codex
- 公开文章提供 Markdown 版本、/llms.txt 与 WebMCP 搜索

## 适用场景

- 自托管搭建个人博客并管理评论、主题与插件
- 把已有前端接入为 headless CMS 内容源
- 通过 AI 助手整理旧文章标签、审阅评论
- 让兼容 AI 工具按 Markdown 与 llms.txt 读取站点文章

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L31: - **Manage the blog in conversation.** Ask “Which posts still need tags?” Have the agent suggest tags for each one.
> L35: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode

## 星数曲线

```mermaid
xychart-beta
    title "Mereithhh/vanblog 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3578 --> 3584
    line [3582, 3583, 3580, 3581, 3582, 3579, 3581, 3582, 3583, 3583]
```

2026-12-16 3,582 → 2026-12-28 3,583（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `15fe74ae9eb7` · [字段定义](../../DATASET.md)*
