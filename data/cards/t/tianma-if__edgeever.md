# tianma-if/edgeever

⭐ 4,417 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/tianma-if/edgeever) · [官网](https://edgeever.org) · 个人维护 · 中文 README

**开源三栏笔记与知识库应用，支持多端同步与 AI Agent 接入**

EdgeEver 是一个开源的笔记与知识库工作区，保留树视图·笔记列表·编辑器的三栏工作流，提供富文本/Markdown 双模式编辑、白板、思维导图、多维表格、网页剪藏（20+ 平台解析器）、Notion 与飞书双向同步、IMAP 邮件采集，以及从 Evernote/Obsidian/Notion 等的一键导入。AI 部分包括侧边栏助手（BYOK，兼容 OpenAI/Anthropic/Gemini 及自定义端点）、对话式生成思维导图/图表/信息图、音视频转写，以及内置 Remote MCP 与桌面 ACP 供外部 Agent 读写笔记。可在 Cloudflare 免费额度内 Serverless 部署，或经 Docker 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三栏工作流 + 富文本/Markdown 双模式编辑器，支持 10,000+ 笔记规模的全文检索
- 内置 Remote MCP（白名单权限）与桌面 ACP，可驱动 Codex、Claude Code 等本地 Agent
- 20+ 平台结构化网页剪藏解析器（小红书、X、知乎、飞书、B站等）
- 一键迁移 Evernote/Obsidian/Notion/SiYuan/Joplin 等，支持 CSV/XLSX 导入

## 适用场景

- 在 Cloudflare 免费额度上自托管个人知识库，多端即时同步
- 用浏览器剪藏把网页/社交平台文章存入自己的笔记实例
- 通过 MCP 让 AI Agent 读写我的笔记库
- 从 Evernote/Obsidian 迁移笔记并保留层级与附件

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L26: EdgeEver is a modern, open-source notes and knowledge base workspace. It preserves the classic, high-efficiency thr
> L83: |**AI & Agent Collaboration**|• **Companion AI Assistant & BYOK**: Sidebar AI for summaries, proofreading, translat

## 星数曲线

```mermaid
xychart-beta
    title "tianma-if/edgeever 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 3290 --> 4519
    line [3392, 3436, 3458, 3475, 3495, 3524, 3559, 3605, 3666, 3732, 3801, 3846, 3872, 3918, 3989, 4030, 4069, 4133, 4204, 4235, 4258, 4272, 4292, 4332, 4364, 4417]
```

2026-11-19 3,392 → 2026-12-18 4,417（+1,025）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `463d80f2022b` · [字段定义](../../DATASET.md)*
