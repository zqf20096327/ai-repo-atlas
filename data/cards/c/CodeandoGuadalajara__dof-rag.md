# CodeandoGuadalajara/dof-rag

⭐ 27 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/CodeandoGuadalajara/dof-rag) · [官网](https://codeandoguadalajara.github.io/dof-rag-website/) · 组织维护

**检索增强问答系统：探索墨西哥联邦官方公报 DOF 各期内容**

针对墨西哥 Diario Oficial de la Federación（DOF）的 RAG 问答与检索系统：提供脚本下载各期 PDF/Word 文档并转换为 Markdown，提取 BM25（FTS5）与二进制 embeddings（jina-v5）索引，支持词法、向量与混合检索；带工具型 agent（搜索文档、检索证据、读取 chunks）、检索评估脚本（42 题人工策展问题）及人工评估 Web 应用（Air + Clerk，含队列与双进程架构）。运行需 Python 3.14（mise/uv 管理）；混合检索需 vec0 索引与 GGUF embeddings 服务器。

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

- 下载/转换/索引 DOF 文档的完整流水线，支持每日自动更新且可断点续跑
- 词法（FTS5/BM25）、向量（vec0）与混合检索三种模式
- 工具型 agent 与检索评估脚本（MRR、all-hop@20 等指标，结果确定性版本化）
- 人工评估 Web 应用：匿名阅读、限题、队列可见、Clerk 管理角色

## 适用场景

- 查询墨西哥联邦公报历史各期的法律文件内容
- 对官方公报语料做检索质量评估与对比
- 基于本地模型搭建自托管的公报问答服务

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: dof-rag es un chat y un sistema de consulta por generación aumentada para explorar las ediciones del Diario Oficial 
> L142: - `agent_tools/`: agente de herramientas (buscar documentos, buscar evidencia, leer chunks) con recuperación léxic
> L149:  Reporte en `reports/eval_v4_retrieval.md` y resultados deterministas versionados en `eval/cache/eval_v4_full_comp

## 星数曲线

```mermaid
xychart-beta
    title "CodeandoGuadalajara/dof-rag 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-10", "2026-12-25"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-26 25 → 2026-12-25 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `694d512520ec` · [字段定义](../../DATASET.md)*
