# RISE-UNIBAS/humanities_data_benchmark

⭐ 36 · Python · GPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/RISE-UNIBAS/humanities_data_benchmark) · [官网](https://rise-services.rise.unibas.ch/benchmarks/) · 组织维护

**面向人文研究者的 LLM 基准套件：评估模型在数字人文任务上的表现**

由巴塞尔大学 RISE 项目维护的基准数据集与评测脚本套件，包含 13 个数字人文基准（转写、结构化信息抽取、文档版面分析），每个任务配有图像/文本输入、提示词、真值标注与评分脚本，并记录成本与运行时间。结果每晚重建为带排行榜的网站，分析数据以 Parquet 表发布在 Zenodo（CC BY 4.0）。基准采用 MAJOR.MINOR.PATCH 版本化，评分规则变更后所有已存运行重新打分以保证可比性。安装需克隆仓库、建虚拟环境并 pip 安装依赖，配置各 provider 的 API key 后运行测试脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个数字人文基准：转写、信息抽取、文档版面分析，均配有真值与评分脚本
- 结果网站含排行榜、每千文档成本、95% 抽样边际与最多四模型并排比较
- 基准按语义化版本管理，规则变更后自动重算历史运行分数
- 支持本地后端（OpenCV、DocLayout-YOLO、Grounding DINO、SAM 3）且可自行扩展

## 适用场景

- 为人文研究任务选择合适的 LLM 提供可量化依据
- 对历史文献转写与元数据抽取做标准化评测
- 比较不同模型在人文数据上的成本效率

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L6: This repository contains benchmark datasets (images and text files), prompts, ground truths, and evaluation
> L23: Benchmarking is the process of systematically evaluating and ranking various models for specific tasks using

## 星数曲线

```mermaid
xychart-beta
    title "RISE-UNIBAS/humanities_data_benchmark 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-18", "2026-12-02", "2026-12-09", "2026-12-11"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 35, 36, 36]
```

2026-11-12 32 → 2026-12-11 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `81035dd78089` · [字段定义](../../DATASET.md)*
