# johnzfitch/claude-wiki

⭐ 27 · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/johnzfitch/claude-wiki) · [官网](https://www.platform.claude.com) · 个人维护

**给开发者和 AI agent 用的 Claude 文档 Markdown 镜像仓库**

Anthropic Claude 官方文档的非官方 Markdown 镜像，覆盖 API 平台、Claude Code、Agent SDK、MCP、帮助中心、发布说明、工程博客、研究与系统卡等。每个上游页面对应一个 .md 文件，带 YAML frontmatter（source_url/updated/published/description），并提供 index.jsonl 索引、llms.txt 目录图与 AGENTS.md，供 AI agent 读取。每日拉取合并更新并生成按日 changelog。内容版权归 Anthropic，仅收录英文页面，不含图片视频。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个上游页面对应一个 .md 文件，带 YAML frontmatter 元数据
- 每日同步上游并生成按日 changelog
- 提供 index.jsonl 索引与 llms.txt / AGENTS.md 供 AI agent 使用
- 覆盖 Claude API、Claude Code、Agent SDK、MCP、Help Center 等多源

## 适用场景

- 离线阅读和全文搜索 Claude 官方文档
- 把文档直接喂给 AI agent 作为参考资料
- 追踪 Anthropic 文档与发布说明的每日变更
- 通过旧 URL 反查迁移后的新文档页面

## 场景标签

 · 领域:文档/知识聚合

## 证据(README 行号)

> L1: Claude Wiki: an unofficial Markdown mirror of Claude
> L9: Claude Wiki is a mirror of Anthropic's Claude documentation in Markdown. It covers the Claude API, Claude Code, the 

## 星数曲线

```mermaid
xychart-beta
    title "johnzfitch/claude-wiki 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-03 27 → 2027-01-02 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `ae9b83ff8c2c` · [字段定义](../../DATASET.md)*
