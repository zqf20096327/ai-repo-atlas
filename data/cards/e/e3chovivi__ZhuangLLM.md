# e3chovivi/ZhuangLLM

⭐ 50 · HTML · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/e3chovivi/ZhuangLLM) · 个人维护 · 中文 README

**以人工反馈驱动的 agentic 数据工程构建壮语-中文翻译模型**

面向低资源语言壮语的翻译研究项目：以人工设定标准与反馈、agent 执行批量判断的方式，将 4,455 份源文档（2,502 万字符）加工为 149,224 条训练样本，训练一个 9B 壮语-中文翻译模型。发布四阶段数据管线脚本、评分代码、对齐样本、人工参考测试集、292 条语法规则及两个检索模型权重。数据管线需 OpenAI 兼容接口无需 GPU；训练成本披露为单卡 24GB（QLoRA）、总花费 1,000 元以内。仓库声明为预印本/技术报告，未经同行评审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段 agentic 数据工程管线：分段语言分类、同题分组对齐、指令数据构建、聚合
- 79.3% 训练目标不涉及模型生成，89.7% 答案为人类原文
- 发布 9B 翻译模型结果、两个人工参考测试集与全部预测和评分代码（可一条命令复算）
- 两个 Apache-2.0 检索模型权重发布于 Hugging Face

## 适用场景

- 为壮语-中文翻译训练或复现低资源翻译模型
- 复用对齐样本与语法规则做低资源语言数据构建
- 以离线 HTML 审查表逐句审计翻译结果

## 场景标签

`微调` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: The purpose of that labour is not data cleaning as such, but training a model that translates between Zhuang and Ch
> L86: - **An agentic data-engineering pipeline** (`data_pipeline/`) with all four stages: segmentation and language class

## 星数曲线

```mermaid
xychart-beta
    title "e3chovivi/ZhuangLLM 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27", "2026-12-29"]
    y-axis "stars" 4 --> 54
    line [8, 15, 22, 31, 36, 45, 49, 50, 50]
```

2026-12-16 8 → 2026-12-29 50（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f195a1f18dd9` · [字段定义](../../DATASET.md)*
