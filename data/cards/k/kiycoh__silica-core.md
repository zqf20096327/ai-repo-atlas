# kiycoh/silica-core

⭐ 72 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/kiycoh/silica-core) · [官网](silica-agent.dev) · 个人维护

**面向编码 agent 的本地证据检索引擎：文件/搜索/读取经 MCP 交付**

对单一根目录下的 markdown、代码、PDF 和 office 文件建立索引，提供 silica_search（带路径、章节、行号、coverage、terms_absent 等评分字段）、silica_files、silica_read、silica_code_pack（AST 上下文包）和 silica_write_note 五个工具，通过 MCP 服务器供给 Claude Code、Cursor 等 harness，或以 shell 命令输出相同 JSON。默认 BM25 词法检索，可加装 model2vec 静态嵌入的稠密分支（无需 torch/GPU），嵌入与重排模型可选装于 NVIDIA GPU 或 Apple Silicon。声明不调用 API key 与网络，检索循环由 harness 自行控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 词法检索为默认路径，无需 API key 与网络
- 可选稠密分支基于 model2vec 静态模型，不依赖 torch 与 GPU
- 检索结果带 coverage、terms_absent、matched_terms 等量化字段表达“无法回答”
- 五工具经 MCP 或 shell 命令双形态交付，并附 Python Engine 库接口

## 适用场景

- 给 Claude Code 等编码 agent 提供仓库内文件定位与读取工具
- 对 arXiv 论文等 PDF 文献夹做带页码出处的检索
- 对 Obsidian 笔记库按 frontmatter 属性过滤检索

## 场景标签

`语义搜索` `知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L11: serves them to Claude Code, Cursor, Hermes, Codex, OpenCode and every other popular harness, as MCP tools or as she
> L13: to judge it by. The harness owns the loop.
> L79: TOOLS.md. Nothing needs an API key or a network.

## 星数曲线

```mermaid
xychart-beta
    title "kiycoh/silica-core 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-25", "2026-12-26"]
    y-axis "stars" 69 --> 73
    line [70, 71, 72, 72]
```

2026-11-27 70 → 2026-12-26 72（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `7e55ca050d47` · [字段定义](../../DATASET.md)*
