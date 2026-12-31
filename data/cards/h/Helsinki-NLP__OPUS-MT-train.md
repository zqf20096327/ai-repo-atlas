# Helsinki-NLP/OPUS-MT-train

⭐ 407 · Makefile · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Helsinki-NLP/OPUS-MT-train) · 组织维护

**训练 Opus-MT 开源神经翻译模型的脚本集**

基于 MarianNMT 与 OPUS 语料的 NMT 训练脚本包，通过 Makefile 目标组织训练、评估、发布与回译、微调、枢轴语言翻译等任务流程。项目同时收录可下载的预训练模型信息（Apache 2.0 或 CC-BY 4.0 许可）。README 自述文档尚需完善，训练目标依赖特定环境，目前仅在芬兰 CSC HPC 集群上可良好运行；用户需自行调整 lib/env.mk 环境配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 make 命令驱动的多语言 NMT 训练/评估/发布流程
- 文档覆盖回译、微调、枢轴语言翻译等任务
- 附带预训练模型下载信息（Apache 2.0/CC-BY 4.0）
- 支持低资源模型与 Tatoeba MT Challenge 训练教程

## 适用场景

- 为特定语言对训练自定义机器翻译模型
- 在 HPC 集群上批量训练与评估 NMT 模型
- 查找并下载 OPUS-MT 预训练模型

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: This package includes scripts for training NMT models using MarianNMT and OPUS data for OPUS-MT. More details are gi
> L25: make SRCLANGS="fi et" TRGLANGS="da sv en" train

## 星数曲线

```mermaid
xychart-beta
    title "Helsinki-NLP/OPUS-MT-train 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-14", "2026-12-31"]
    y-axis "stars" 404 --> 408
    line [405, 406, 407, 407]
```

2026-12-01 405 → 2026-12-31 407（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4513d8074e3d` · [字段定义](../../DATASET.md)*
