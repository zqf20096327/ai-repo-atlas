# andrewtab4-commits/LSLM

⭐ 28 · HTML · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/andrewtab4-commits/LSLM) · [官网](https://huggingface.co/NoMusic/LSLM-1) · 个人维护

**本地运行的小型语言模型应用：知识放在可更换的知识包中并逐条引用来源**

LSLM 是一个本地离线问答应用：模型权重只保留语言与推理能力，事实存放在磁盘上可添加、替换、组合的 knowledge packs（SQLite FTS5/BM25 全文检索）中，问答时搜索启用的知识包、基于检索内容作答并给出 [1][2] 编号引用，无来源时声明不知。基于 llama.cpp 运行 GGUF 模型（自带 ~253M 自训模型），通过 uv 安装，Python 标准库实现本地 Web 界面，整个应用约需 3 GB 内存；另附 LoRA 训练与评测脚本。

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

- 知识与权重分离：换知识包即换领域，无需重训模型
- 每条事实性回答附编号引用，可点开对应原文段落
- 知识包为 SQLite 全文索引，按需从磁盘读取，包体积几乎不影响内存
- 提供 Wikipedia dump 构建知识包脚本与 LoRA 微调工具链

## 适用场景

- 在普通笔记本上离线获得带来源引用的百科问答
- 企业用更换知识包的方式更新模型知识而无需重训
- 构建自己的笔记/手册知识包并让模型基于其作答

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **LSLM is a logical small language model: it reasons and talks, but looks facts up in swappable
> L18: When a question needs a fact, LSLM searches the enabled packs, reads what it found and answers
> L91: question ──► model ──► search_knowledge("keywords") ──► packs (SQLite full-text, on disk)

## 星数曲线

```mermaid
xychart-beta
    title "andrewtab4-commits/LSLM 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3 --> 30
    line [5, 7, 23, 25, 26, 27, 28]
```

2026-12-05 5 → 2026-12-25 28（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `06178346faf1` · [字段定义](../../DATASET.md)*
