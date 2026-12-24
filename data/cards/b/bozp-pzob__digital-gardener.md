# bozp-pzob/digital-gardener

⭐ 88 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/bozp-pzob/digital-gardener) · [官网](https://digitalgardener.io) · 个人维护

**把网页/RSS/GitHub 素材整理为可检索 Markdown 笔记的 CLI**

Digital Gardener 提供 Node.js 命令行工作流：采集端运行既有插件配置从网页、RSS/Atom、GitHub 仓库、Discord 等来源抓取素材并存入 SQLite；garden CLI 将素材导入本地工作区，生成带引文摘录（quoteExcerpt 经 span 校验）的常青笔记，支持 FTS5 本地搜索、人工编辑冲突提案、版本回滚与 GitHub Pages 发布。LLM 合并为可选项，零 API key 即可完成采集与搜索；并以只读 stdio MCP 服务器接入编码代理。无前端或 API 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多来源采集管道（网页/RSS/GitHub）+ SQLite 存储
- 零 API key 快速上手，LLM 合并为显式配置项（ollama/openai/openrouter）
- 引文逐字校验的来源锚定与去重合并的常青笔记
- 只读 MCP 服务器（OPEN_READONLY、trusted_schema=OFF 等防护）

## 适用场景

- 把分散的资讯来源沉淀为可搜索的个人知识库
- 将已有采集数据库导入私有花园并生成摘要笔记
- 通过 MCP 让 Claude Code/Cursor 只读检索自己的笔记
- 发布静态笔记站点到 GitHub Pages

## 场景标签

`知识库管理` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: Digital Gardener 2.0 provides two command-line workflows. The collection runners use existing plugin configurations 
> L44: ## 60-Second Quickstart (Zero API Keys Required)
> L57: `update` re-fetches active web, feed and GitHub sources and refreshes clippings first. It **never** silently spends

## 星数曲线

```mermaid
xychart-beta
    title "bozp-pzob/digital-gardener 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-11-25 88 → 2026-12-24 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ce3047656793` · [字段定义](../../DATASET.md)*
