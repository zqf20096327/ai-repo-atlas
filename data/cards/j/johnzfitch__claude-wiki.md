# johnzfitch/claude-wiki

⭐ 27 · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/johnzfitch/claude-wiki) · [官网](https://www.platform.claude.com) · 个人维护

**面向开发者与 agent 的 Anthropic Claude 文档 Markdown 镜像**

非官方的 Anthropic Claude 文档 Markdown 镜像，每日对照上游检查，每篇上游页面对应一个 .md 文件，可离线阅读、grep、diff 或交给模型。内容覆盖 Claude Code、Agent SDK、API 指南与参考、MCP 规范、Help Center、发布说明、博客、研究文章与论文 PDF 等，按主题分目录组织，附 YAML frontmatter、索引、index.jsonl 与面向 agent 的 llms.txt。声明与 Anthropic 无隶属关系，内容仍归 Anthropic 条款约束。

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

- 每个上游页面对应一个 .md 文件，每日对照上游更新
- 提供 index.jsonl 与 llms.txt，便于程序化检索与 agent 使用
- 路径映射表可从上游 URL 推断本地文件路径
- 对疑似关闭 agent 安全控制的语句改写并标注 [reworded in this mirror]

## 适用场景

- 离线阅读或 grep/diff 检索 Claude 文档
- 把文档作为语料提供给模型或 agent
- 通过 index.jsonl 查找已被上游重定向的旧地址页面

## 场景标签

 · 领域:文档/知识聚合

## 证据(README 行号)

> L3: An unofficial Markdown mirror of Anthropic's Claude documentation, checked against upstream every day. One plain `.m
> L82: `index.jsonl` has one line per page with its `path`, `url`, `title` and `description`, and where known `published`,

## 星数曲线

```mermaid
xychart-beta
    title "johnzfitch/claude-wiki 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-27"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-28 26 → 2026-12-27 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6340b96e2e3c` · [字段定义](../../DATASET.md)*
