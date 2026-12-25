# waylondev/kb-pilot

⭐ 33 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/waylondev/kb-pilot) · 个人维护

**给 AI Agent 的 Git 原生知识库技能：TOC+行号替代向量库**

kb-pilot 是一组面向 AI Agent 的技能（kb-ingest/kb-chat，可选 kb-polish），为有清晰标题层级的 Markdown 知识库生成 TOC 与行号索引，LLM 据此导航原文并回答，答案附 `#L{start}-L{end}` 行级引用与自校验流程。元数据以 JSON 存于 `.kb/`，原文零改动，删除 `.kb/` 即完全卸载。更新靠编辑源文件后重新 ingest，团队协作走 Git push/pull。仅适用有界（数十到数百篇）、结构清晰的知识库，需 Python 3.10+ 与 Git，核心脚本仅用标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需向量库、分块与嵌入，索引用 TOC + 行号 + 完整原文
- 答案提供行级精确引用，VSCode 中可点击跳转源文件
- 元数据全部为 JSON 且 Git 追踪，删除 `.kb/` 即卸载
- 核心脚本仅依赖 Python 标准库，无第三方依赖

## 适用场景

- 让 Agent 回答内部政策、产品手册、技术文档问题并附精确出处
- 把团队 Git 仓库初始化为知识库，更新即 git pull
- 答案出错时直接改源文件再重新 ingest 修正

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: > TOC + source = knowledge base. Let the LLM read like a human, instead of shredding books into a vector database.
> L30: kb-pilot is not a universal replacement for every RAG system. It is a focused choice for **bounded, well-structured
> L48: **Prerequisites**: Python 3.10+, Git. The **core** scripts (`kb-ingest`, `kb-chat`) use only the Python standard li

## 星数曲线

```mermaid
xychart-beta
    title "waylondev/kb-pilot 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-12-18 33 → 2026-12-25 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fc69282c7c10` · [字段定义](../../DATASET.md)*
