# brs-aydin/parqclean

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/brs-aydin/parqclean) · 组织维护

**为土耳其语 LLM 训练清洗 Parquet/HF 数据集的 CLI**

交互式 Python CLI，批量清洗大型 Parquet 文件或 Hugging Face 数据集：去除 HTML 与 Unicode 归一化、修复 mojibake、按 TCKN 校验和过滤含土耳其身份证号的行、BLAKE2b-128 精确去重，流式输出单列 text 的 Parquet（可选 JSONL）。数据不全量载入内存，处理结束输出各过滤器的丢行统计报告。面向训练土耳其语模型的科研者与工程师，及需 KVKK/GDPR 合规去 PII 的数据团队。局限：不支持近重复检测，单线程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TCKN 校验和验证过滤含身份证号的行（KVKK/GDPR）
- ftfy + latin-1/cp1254/cp1252 重解码修复 mojibake
- BLAKE2b-128 精确去重与流式分批读写
- 支持单文件/文件夹/glob/Hugging Face repo id 多种输入

## 适用场景

- 把 Common Crawl、论坛、问答数据清洗成土耳其语训练语料
- 按自定义质量标准过滤 Hugging Face 数据集
- 训练数据中去除了TCKN个人数据以满足合规要求

## 场景标签

 · 领域:LLM 数据准备/文本预处理

## 证据(README 行号)

> L11: **ParqClean** is an interactive Python CLI that cleans text in large **Parquet** files or **Hugging Face** datasets
> L13: It is built for turning raw web, forum or Q&A data into a clean corpus for Turkish LLM pre-training, fine-tuning or
> L206:     P2 --> LLM[LLM pre-training /<br/>fine-tuning / RAG]

## 星数曲线

```mermaid
xychart-beta
    title "brs-aydin/parqclean 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6ada68a81940` · [字段定义](../../DATASET.md)*
