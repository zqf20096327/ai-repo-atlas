# Mereithhh/vanblog

⭐ 3,582 · TypeScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Mereithhh/vanblog) · [官网](https://vanblog.mereith.com) · 个人维护 · 中文 README

**自托管的 AI 辅助博客与无头 CMS，支持对话管理博客**

开源自托管博客平台与无头 CMS：提供 Markdown/富文本编辑、实时预览、修订历史、评论管理、图片处理（本地或 S3 兼容存储）、15 套主题与 12 个内置插件。AI 部分：编辑器内选中段落做缩短/翻译等改写并逐行对比、内置 VanBlog Agent 可查找文章、整理标签、管理评论（默认编辑前询问）、通过 MCP 接入外部客户端，公开文章提供 Markdown 版本与 /llms.txt 供 AI 工具读取。支持 DeepSeek、OpenAI、Anthropic 或本地 Ollama 模型，也可完全不用模型写作。Docker 单容器运行，支持 SQLite 或沿用 MongoDB。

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

- 编辑器内 AI 改写：逐行对比、接受或撤销
- VanBlog Agent 对话式管理文章标签与评论，默认操作前询问
- 内置 MCP 服务器提供 50 个工具，可接入 Claude Code/Cursor/Codex
- 公开文章提供 Markdown 版本与 /llms.txt，兼容 WebMCP 检索

## 适用场景

- 搭建个人博客并用对话方式整理标签、管理评论
- 把已有前端接成无头 CMS，通过 API 导出文章
- 在写作时用 AI 对段落做改写并逐行审阅
- 让外部 MCP 客户端把一组 commit 转成草稿

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7:  An open-source, self-hosted AI-native blog and headless CMS.
> L30: - **Edit in place.** Select a paragraph, shorten or translate it, then compare the changes line by line. Save your 
> L35: Use DeepSeek, OpenAI, Anthropic or a local Ollama model. You can also write in Markdown or rich text without a mode

## 星数曲线

```mermaid
xychart-beta
    title "Mereithhh/vanblog 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3578 --> 3584
    line [3582, 3583, 3580, 3581, 3582, 3579, 3581, 3582]
```

2026-12-16 3,582 → 2026-12-26 3,582（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `943f4ace1b46` · [字段定义](../../DATASET.md)*
