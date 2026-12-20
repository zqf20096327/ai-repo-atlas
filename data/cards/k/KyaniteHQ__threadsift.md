# KyaniteHQ/threadsift

⭐ 5 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/KyaniteHQ/threadsift) · 组织维护

**自托管的个人阅读库：贴入链接，agent 提炼要点并生成小型 wiki**

Threadsift 是一个可自行部署的阅读库应用：用户贴入保存的链接，agent 为每条 Item 生成 Digest（标题、主题、标签、两行摘要与要点），对 Reddit/X 帖子只保留有增量信息的评论。库内提供搜索、按阅读状态/来源/主题/标签过滤、List/Grid 布局、高亮与笔记，agent 还会为每个 Topic 写概览、推荐关联条目并按周提出合并标签等提案供用户确认。部署方式为 Cloudflare Workers（需付费计划）或本机容器（Podman/Docker），AI Provider 由用户在设置中自行选择。README 声明 v1 尚未发布，暂勿真实使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- agent 为每条 Item 生成 Digest 并筛选 Reddit/X 评论区中有增量信息的评论
- agent 维护 Topic 概览、关联条目并按周提出库整理提案供用户确认
- 支持浏览器扩展、手机分享、HTTP API 与 MCP 多种保存链接方式
- 容器与 Cloudflare 双部署路径，自带 3 Styles/4 Themes 外观设置

## 适用场景

- 自托管保存与整理读过的文章和帖子
- 让 agent 从 Reddit/X 长帖中提炼要点和有用评论
- 把散落的链接沉淀为带主题页的小型个人知识库
- 通过 API 或 MCP 让脚本和 agent 向库中添加条目

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: Threadsift is a reading library you host yourself. Paste a link to something you saved, and an agent keeps the usefu
> L15: An agent writes a Digest for each Item that has text: a clean title, a Topic, up to 3 Tags, a two-line Summary and 
> L59: Pick a Provider in Settings to run the agent. Both install targets support Anthropic, OpenAI, xAI, OpenRouter, an O

## 星数曲线

```mermaid
xychart-beta
    title "KyaniteHQ/threadsift 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-19", "2026-12-20"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-09 4 → 2026-12-20 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `887058a7cd66` · [字段定义](../../DATASET.md)*
