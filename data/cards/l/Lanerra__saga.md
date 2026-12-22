# Lanerra/saga

⭐ 146 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Lanerra/saga) · 个人维护

**本地模型辅助的小说创作桌面与 CLI 工具**

SAGA（Semantic And Graph-enhanced Authoring）是一个基于本地模型的虚构写作系统：从前提生成计划，逐章撰写并审阅，支持段落级回溯、场景修订、分支结局与 Markdown 导出。为每本书维护独立的 Neo4j 图数据库，可选启用 Ollama 嵌入做语义检索。需自备运行中的写作模型（Ollama/LM Studio/llama.cpp 等 OpenAI 兼容端点），不下载模型权重。仅支持 Linux 桌面；审阅可能漏检或误引段落，作者可覆盖有争议的发现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每本书独立的 Neo4j 知识图存储与可选 Ollama 嵌入语义检索
- 逐章审阅工作流：段落链接回溯、场景修订/重写/精确替换、分支结局
- 精确措辞规则（required/forbidden phrases）与作者可覆盖的审阅记录
- 桌面安装器与可选 CLI 共用同一创作代码

## 适用场景

- 用本地模型逐章撰写并人工审阅长篇小说
- 按段落回溯并尝试不同结局的故事分支
- 离线阅读与导出已完成的书籍

## 场景标签

`AI 写作` `知识图谱` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L3: **Semantic And Graph-enhanced Authoring** helps you write fiction with a local
> L4: model. Start with a premise, shape the plan and review one chapter at a time.
> L67: 4. **Approve and draft** locks the plan and writes the first chapter.

## 星数曲线

```mermaid
xychart-beta
    title "Lanerra/saga 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-21", "2026-12-22"]
    y-axis "stars" 112 --> 149
    line [115, 116, 137, 146]
```

2026-11-23 115 → 2026-12-22 146（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `7a56893ff9cf` · [字段定义](../../DATASET.md)*
