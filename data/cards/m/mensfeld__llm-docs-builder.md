# mensfeld/llm-docs-builder

⭐ 95 · Ruby · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mensfeld/llm-docs-builder) · 个人维护

**为 LLM/RAG 优化 markdown 文档并生成 llms.txt 的 Ruby 工具**

面向 AI 消费场景的文档转换工具：将 markdown/HTML 文档处理为 LLM 友好格式，声称可减少 67-95% token 消耗。机制包括相对链接展开为绝对 URL、移除 frontmatter/徽章/注释/重复段落、标题层级上下文归一化以改善 RAG 检索、按 llms.txt 规范生成带 token 数/时间戳/优先级元数据的索引。提供 CLI 命令 compare/transform/bulk-transform/generate，经 Docker 镜像或 RubyGems 分发，并给出 Apache/Nginx 按 User-Agent 向 AI 爬虫提供 .llm.md 版本的配置示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTML 自动转 markdown（表格、代码块、图注）
- 标题层级归一化，使 RAG 分块检索后各节自含上下文
- 按 llms.txt 规范生成含 token 数、时间戳、优先级的增强索引
- CLI 提供 compare 命令对比面向人类与 AI 的 token 差异

## 适用场景

- 发布面向 AI 爬虫的精简版文档站点
- 为 RAG 系统准备自含上下文的分块语料
- CI/CD 中批量转换文档仓库并生成 llms.txt
- 评估现有文档在 LLM 上下文窗口中的 token 占用

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: llm-docs-builder transforms markdown documentation to be AI-friendly and generates llms.txt files. It normalizes li
> L8: **Optimize your documentation for LLMs and RAG systems. Reduce token consumption by 67-95%.**

## 星数曲线

```mermaid
xychart-beta
    title "mensfeld/llm-docs-builder 星数(近 2 点)"
    x-axis ["2026-11-01", "2026-12-04"]
    y-axis "stars" 94 --> 96
    line [95, 95]
```

2026-11-01 95 → 2026-12-04 95（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ed335d88ac78` · [字段定义](../../DATASET.md)*
