# djolex999/vir

⭐ 25 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/djolex999/vir) · [官网](https://virwiki.dev) · 个人维护

**从 Claude Code/Codex 会话自动构建个人 LLM Wiki 知识库**

CLI 工具：读取 Claude Code 与 Codex 会话转录，先做结构化过滤（排除子代理、工作流转录），再用 Haiku/Sonnet 混合路由分类并蒸馏为分类 markdown 笔记（模式/坑/决策/工具），写入用户自有的笔记文件夹，无服务器无账号。四类输入（会话、网页剪藏、PDF、其他应用笔记）汇入同一向量空间，`vir query` 检索并合成回答；MCP 服务器使 agent 会话中可查询历史决策；重复教训经逐条确认后写入 CLAUDE.md。压缩会话需 Node 22.15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话转录回溯蒸馏为带置信度评分的分类 markdown 笔记
- MCP 服务器与 vir query 提供 agent 可检索的知识库
- 重复教训提炼为规则，经确认后写入 CLAUDE.md/AGENTS.md
- 成本透明：--dry-run 估算费用，本地 cost.log 记录实际开销

## 适用场景

- 把数月 Claude Code 历史会话一次性变成可查询知识库
- 让编码 agent 会话中查阅过往决策而不是重新踩坑
- 在 Obsidian 图谱中浏览和管理项目知识笔记

## 场景标签

`知识库管理` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L96: Vir reads your agents' session transcripts, filters out the noise, classifies
> L108: Everything embeds into one vector space (Ollama, optional, TF-IDF fallback).
> L109: `vir query "<question>"` searches it and synthesizes an answer. An MCP server

## 星数曲线

```mermaid
xychart-beta
    title "djolex999/vir 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-10", "2026-12-16", "2026-12-19", "2026-12-25"]
    y-axis "stars" 20 --> 26
    line [21, 22, 23, 24, 25, 25]
```

2026-11-26 21 → 2026-12-25 25（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `9224ed827df7` · [字段定义](../../DATASET.md)*
