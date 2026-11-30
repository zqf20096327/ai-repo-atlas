# kiycoh/silica-core

⭐ 70 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kiycoh/silica-core) · 个人维护

**给 coding agent 提供本地检索 MCP 工具，不在回路中调用模型**

对会话所在目录下的 markdown、代码、PDF 与 office 文件建立索引，提供 files/search/read/code_pack/write_note 五个工具，以 MCP 服务或 shell 命令两种形态输出带路径、章节、行号与质量信号（coverage/terms_absent）的检索结果；默认 BM25 词法检索，可选 model2vec 静态向量组成混合检索，无需 torch 与 GPU、无需 API key 与网络。通过 setup 命令向 20 余个客户端注册，本体不含模型，回路由 harness 控制。0.10.0 起命令由 silica 改名 silica-core。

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

- 五个 silica_* 工具：文件清单、段落检索、按行/标题读取、AST 上下文包、原子化写笔记
- 检索结果带 coverage、terms_absent、matched_terms 等质量信号供 harness 判停
- BM25 + 可选 model2vec 混合检索，本地运行，无 API key、无网络、无 GPU
- silica-core setup 支持向 claude/codex/cursor 等 20 余个客户端写入注册配置

## 适用场景

- 让 coding agent 在代码库里先检索符号与实现再回答
- 对本地论文 PDF 库提问并要求给出页码与原文出处
- 为 Claude Code 等客户端配置一套本地知识检索 MCP 服务

## 场景标签

`语义搜索` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L11: serves them to Claude Code, Cursor, Hermes, Codex, OpenCode and every other popular harness, as MCP tools or as she
> L13: to judge it by. The harness owns the loop.
> L79: TOOLS.md. Nothing needs an API key or a network.

## 星数曲线

```mermaid
xychart-beta
    title "kiycoh/silica-core 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-02", "2026-11-08", "2026-11-11", "2026-11-30"]
    y-axis "stars" 68 --> 71
    line [70, 69, 70, 69, 70, 70]
```

2026-10-28 70 → 2026-11-30 70（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `44a4f5c20a8b` · [字段定义](../../DATASET.md)*
