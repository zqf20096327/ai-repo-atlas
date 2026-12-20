# RISE-UNIBAS/humanities_data_benchmark

⭐ 36 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/RISE-UNIBAS/humanities_data_benchmark) · [官网](https://rise-services.rise.unibas.ch/benchmarks/) · 组织维护

**面向人文研究者的 LLM 数字人文任务评测基准套件**

包含基准数据集（图像与文本）、提示词、标准答案与评分脚本，用于系统评估各 LLM 在数字人文任务上的表现：转录、结构化信息抽取、文档版面分析共 13 项基准，覆盖巴塞尔地址簿、历史手稿、人事卡等材料。评分结果每晚重建到网站榜单，含 95% 抽样误差与每千份文档成本；全部运行记录以 Parquet 表发布为 CC BY 4.0 数据集。支持配置多家云供应商 API key 与本地检测后端（OpenCV、DocLayout-YOLO 等），基准按语义化版本管理并跨版本重评。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 项数字人文基准：转录、信息抽取、文档版面分析
- 结果网站含排行榜、模型页与逐输入对比，成本与运行时一并记录
- 本地后端支持 OpenCV/DocLayout-YOLO/Grounding DINO/SAM 3，无需 API key
- 基准版本化并在版本变更时重评历史运行，保证分数可比

## 适用场景

- 为历史文献数字化任务选择合适的 LLM 供应商与模型
- 评估模型在 Fraktur 字体或中世纪手稿转录上的表现
- 以成本效率为维度横向比较多模态模型
- 贡献新的人文数据基准并复用评测框架

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: scripts for assessing the performance of large language models (LLMs) on humanities-related tasks. The suite is
> L62: This benchmark suite currently includes the following benchmarks for evaluating LLM performance on humanities tasks
> L176: Tests marked `legacy_test=true` in `benchmarks/benchmarks_tests.csv` are deprecated and are skipped by both `run_s

## 星数曲线

```mermaid
xychart-beta
    title "RISE-UNIBAS/humanities_data_benchmark 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-02", "2026-12-09", "2026-12-20"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-21 34 → 2026-12-20 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `369888eefcfd` · [字段定义](../../DATASET.md)*
