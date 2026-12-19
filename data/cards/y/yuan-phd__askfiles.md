# yuan-phd/askfiles

⭐ 62 · JavaScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/yuan-phd/askfiles) · [官网](https://github.com/yuan-phd/askfiles/releases/latest) · 个人维护 · 中文 README

**全本地 RAG 文档问答应用：答案逐句核验引用**

面向个人用户的 macOS/Windows 桌面应用，对本地文档提问并生成带编号引用的回答：每句回答与所引段落比对，不成立的引用被替换或删除，无出处的句子标 †。文档按章节切分，向量检索（bge-m3）与 BM25 融合排序；内置 Ollama 运行 Qwen3 14B，全部进程绑定 127.0.0.1，首次下载模型后可离线运行。限制：8 GB 内存仅支持浏览与查找；无 Intel Mac 与 Linux 版本；未代码签名，首次启动需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐句引用核验：不成立的引用移除或替换，无出处的句子标 †
- 全本地运行：模型、嵌入、索引、OCR 均在本机，无账号无遥测
- 混合检索：bge-m3 向量搜索与 BM25 关键词索引经倒数排名融合
- Graph 页可视化文档间共享标题、互引、版本关系

## 适用场景

- 对 PDF/Word/Excel 等本地文档提问并获得带页码章节引用的回答
- 处理合同、公文等敏感文档时不希望内容离开本机
- 多文档对比阅读与文献库结构可视化

## 场景标签

`文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: **Ask questions about your own documents and get answers that cite the file, section and page, with everything runni
> L21: - **Fully local.** The language model, the embeddings, the search index and text recognition all run on the machine
> L113: - Ollama is bundled in the app, with its cloud features off. The model is chosen from the machine's memory. Settin

## 星数曲线

```mermaid
xychart-beta
    title "yuan-phd/askfiles 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-16", "2026-12-19"]
    y-axis "stars" 8 --> 72
    line [13, 16, 22, 37, 48, 56, 66, 67, 62, 62]
```

2026-11-22 13 → 2026-12-19 62（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b10782343080` · [字段定义](../../DATASET.md)*
