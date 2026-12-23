# 0dust/OKFy

⭐ 75 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/0dust/OKFy) · 个人维护

**给编码 agent 提供本地可检索、带源引用的文档知识包**

OKFy 将文档网站与本地 Markdown/MDX 文件夹转换为 Open Knowledge Format 格式的知识包：带类型、链接与来源引用的 Markdown 文件，可 Git diff。通过只读 MCP stdio 服务器向 Claude Code、Codex、Cursor 等 agent 提供 search_concepts/read_concept/get_neighbors 等工具，检索为确定性词法搜索，无需嵌入服务或 LLM API key。支持多源工作区、stale-while-refresh 后台刷新与 Obsidian vault 导入；无云端索引、无托管排名服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网站爬取与本地 Markdown/MDX 导入生成 OKF 格式知识包
- 本地 MCP 服务器提供 6 个只读检索工具（搜索/读取/遍历邻居等）
- 确定性词法搜索，无需嵌入服务或 LLM API key
- 保留 URL/文件来源引用，支持 Obsidian wikilink、标签与 frontmatter 语义

## 适用场景

- 让编码 agent 查询项目依赖的框架文档并附带来源引用
- 把团队 Obsidian vault 转成 agent 可检索的知识包
- 多文档源开发工作区的统一 MCP 文档服务
- 用 Git 审查 agent 知识库的变更

## 场景标签

`文档解析` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3:  Open Knowledge Format for AI agents.
> L25: OKFy turns documentation websites and Markdown folders into Open Knowledge Format v0.1-conformant bundles: typed, l
> L57: No embedding service or LLM API key is required. Website sources are cached under `~/.okfy` and can refresh when st

## 星数曲线

```mermaid
xychart-beta
    title "0dust/OKFy 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 73 --> 76
    line [74, 75, 75]
```

2026-11-24 74 → 2026-12-23 75（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c585b4fe4c89` · [字段定义](../../DATASET.md)*
