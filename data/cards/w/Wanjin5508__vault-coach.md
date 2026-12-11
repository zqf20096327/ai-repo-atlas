# Wanjin5508/vault-coach

⭐ 10 · TypeScript · MIT · 推送 2026-11-06 · [GitHub](https://github.com/Wanjin5508/vault-coach) · [官网](https://community.obsidian.md/plugins/vault-coach) · 个人维护

**Obsidian 笔记的引用式问答与学习训练插件**

Obsidian 插件，把用户已有的 Markdown 笔记与文本 PDF 变成学习材料：对选中范围建立索引后提供带标题/摘录/PDF 页码引用的问答，可将主题生成练习考试并本地确定性判分，维护证据优先的概念图与 Learning Map，并基于考试记录计算掌握度、给出复习建议。内置多语言本地 embedding 运行时（约 143 MiB 下载，WASM/ONNX 离线运行），检索支持关键词/向量/混合三种模式；问答与考试需另配一个聊天 LLM，可为本地 Ollama 或 OpenAI 兼容云端服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用式问答：答案回链标题、摘录与 PDF 页码
- 内置本地多语言 embedding 运行时，检索无需单独 embedding 服务
- 练习考试支持简单模式本地 100/0 确定性判分与自适应目标
- 概念图候选关系需人工确认/拒绝/合并，不做静默合并

## 适用场景

- 对多年积累的 Obsidian 笔记提问并核验出处
- 把正在学的主题生成范围化练习考试
- 通过 Learning Map 与掌握度面板决定下一步复习内容
- 在本地 Ollama 环境下保持全流程离线可用

## 场景标签

`知识库管理` `知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L41: Vault Coach turns those separate activities into one evidence-backed learning loop inside Obsidian. It is built for
> L45: - **Evidence before confidence.** Answers link back to headings, excerpts, and PDF pages so you can inspect the sou
> L9: **Cited Q&A · Practice exams · Built-in local embeddings · Learning Map · Mastery tracking · Local or cloud chat mod

## 星数曲线

```mermaid
xychart-beta
    title "Wanjin5508/vault-coach 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-09 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3a7d654e5f5f` · [字段定义](../../DATASET.md)*
