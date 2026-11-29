# kiycoh/silica-core

⭐ 70 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/kiycoh/silica-core) · 个人维护

**为编码 agent 提供本地文件检索 MCP 工具，无模型参与**

Silica 对一个根目录下的 markdown、代码、PDF 与 office 文件建索引，向 Claude Code、Cursor、Codex 等客户端以 MCP 工具或 shell 命令形式提供 files/search/read/code_pack/write_note 五个工具，返回路径、章节、行号与评分字段（coverage/terms_absent/matched_terms）。检索走 BM25 词法路径，可选加装 model2vec 静态嵌入做混合检索，无需 torch 与 GPU，不上传数据、无需 API key。通过 uv/pipx 安装，或作为 Claude Code 插件一键安装；0.10 起命令由 silica 更名为 silica-core。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个检索/写入工具经 MCP 或 shell 提供，命中带路径、页码、行号与评分
- BM25 词法检索为默认路径，可选 model2vec 静态嵌入混合检索（无 GPU）
- silica-core setup 支持注册 20+ 客户端配置
- code_pack 按 AST 在字符预算内打包源文件上下文

## 适用场景

- 让编码 agent 在会话目录里检索代码符号与文档段落
- 对本地 arXiv 论文集提问并引用到页与行
- 为 PDF 转换笔记提供过期检测与溯源

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L10: Silica indexes the markdown, code, PDFs and office files under one root and
> L11: serves them to Claude Code, Cursor, Hermes, Codex, OpenCode and every other popular harness, as MCP tools or as she
> L13: to judge it by. The harness owns the loop.

## 星数曲线

```mermaid
xychart-beta
    title "kiycoh/silica-core 星数(近 6 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-02", "2026-11-08", "2026-11-11", "2026-11-29"]
    y-axis "stars" 68 --> 71
    line [70, 69, 70, 69, 70, 70]
```

2026-10-27 70 → 2026-11-29 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `8422db7902c7` · [字段定义](../../DATASET.md)*
