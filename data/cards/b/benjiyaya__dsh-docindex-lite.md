# benjiyaya/dsh-docindex-lite

⭐ 3 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/benjiyaya/dsh-docindex-lite) · 个人维护 · 中文 README

**给 DeepSeek Harness 代理的本地无向量 RAG 知识库插件**

DSH（DeepSeek Harness）插件：把 PDF、Markdown、txt、Word 文档解析为标题树存入单个 SQLite 文件，检索时先 BM25 词法排序，置信度不足时让会话模型沿文档树逐层推理定位，输出带 document›section›subsection 出处的片段并按 token 预算打包。附侧边栏页面：文档表格、3D 知识图谱、检索测试；用 tf-idf 余弦做重复文档检测。仅面向只读文本的开源模型，不支持扫描件；与完整版 dsh-docindex 不能同时安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无向量 RAG：BM25 快速通道 + 置信度不足时按文档树推理下探
- 整个知识库是单个 SQLite 文件，使用 Node 内置 node:sqlite 无需原生编译
- tf-idf 余弦重复检测，≥0.85 拒绝入库、中间区间告警
- 侧边栏页面提供文档表、3D 知识图谱与检索测试，经 DSH 认证 /api 路由通信

## 适用场景

- 让本地开源模型的代理能引用 PDF/Word 笔记回答问题
- 为中文日文韩文等无空格文本建可检索知识库（字符 bigram 索引）
- 防止同一文档重复入库并保留可复索引的源文件
- 无头模式下只用工具做检索，关闭 UI

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: **A local, vectorless RAG knowledge base for DeepSeek Harness, made for open-source models that read text.**
> L72: |**DSH**|a profile with `@deepseek-ai/dsh-base` ≥ `0.1.0-rc.5`; DSH 0.2.x itself needs Node ≥ 24.9|
> L81: dsh plugin --profile web add github:benjiyaya/dsh-docindex-lite

## 星数曲线

```mermaid
xychart-beta
    title "benjiyaya/dsh-docindex-lite 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `c99305718199` · [字段定义](../../DATASET.md)*
