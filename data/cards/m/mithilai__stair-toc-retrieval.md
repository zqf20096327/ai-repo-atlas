# mithilai/stair-toc-retrieval

⭐ 17 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/mithilai/stair-toc-retrieval) · [官网](https://medium.com/@mithilmaske/i-built-stair-from-scratch-a-retriever-that-returns-section-names-not-chunk-ids-22882a7b4cd8) · 个人维护

**给检索研究者的 STAIR 开源复现：返回章节标题而非 chunk ID**

对论文 STAIR 的独立复现：用书的目录作为文档标识，微调 Mistral-7B（QLoRA 4-bit）将目录加问题映射到真实章节标题，推理输出经 trie 约束解码，只允许生成存在的章节名。索引存于模型权重，无向量库；新增文档需重新训练。附 BM25 与消融对比、显著性检验脚本、基准缺失标注审计及实验记录复算工具。作者声明仅在一本书上评估、训练 4 个 epoch，结果为该代码库的基线而非对方法本身的评价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- trie 约束解码使模型只能输出真实章节标题，测得幻觉率 0.00%
- Mistral-7B 4-bit QLoRA 训练峰值 5.01 GB 显存，可在 8 GB 消费级显卡运行
- 提供显著性检验脚本与基准不可回答率审计工具
- verify_results.py 无需加载模型即可复算已保存的测试指标

## 适用场景

- 研究结构感知生成式检索并复现论文实验
- 对比基于 chunk 的传统 RAG 与目录式检索的差异
- 在单卡消费级 GPU 上跑通一个小规模生成式检索训练

## 场景标签

`RAG` `微调` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L8: A from-scratch implementation of **STAIR (STructure Aware Information Retriever)**, a generative retrieval method th
> L12: A retriever that returns section names, not chunk IDs. A table of contents feeds a fine-tuned Mistral-7B model whos
> L79: Mistral-7B-Instruct-v0.2 with 4-bit QLoRA fits in **5.01 GB of VRAM** at ~1,100-token examples, so this runs on a c

## 星数曲线

```mermaid
xychart-beta
    title "mithilai/stair-toc-retrieval 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-03 13 → 2027-01-01 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `dc51aeb0ad14` · [字段定义](../../DATASET.md)*
