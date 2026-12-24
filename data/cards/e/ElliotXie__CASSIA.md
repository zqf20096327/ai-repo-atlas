# ElliotXie/CASSIA

⭐ 114 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ElliotXie/CASSIA) · [官网](https://elliotxie.github.io/CASSIA/) · 组织维护 · 中文 README

**用多智能体 LLM 对单细胞测序数据做细胞类型注释**

CASSIA（Collaborative Agent System for Single-cell Interpretable Annotation）以多智能体 LLM 流水线对单细胞 marker 数据进行细胞类型注释，核心功能包括批量注释、质量评分、AnnotationBoost 难聚类处理、亚聚类与自动合并、自动基准评测。提供 Python 包与 CLI、R 包及 Web UI（cassia.bio）三种使用方式。任何 OpenAI 兼容 API 端点均可接入，也支持本地 LLM；首次使用需配置 API key。结果以带完整分析历史的 HTML 报告输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体 LLM 单细胞注释流水线，含批量注释、质量评分与 AnnotationBoost 难聚类增强
- 支持任意 OpenAI 兼容 API 端点及本地 LLM（localhost 免 API key）
- 提供 Python 包+CLI、R 包、Web UI 三种使用方式
- 内置自动注释基准评测，用 LLM 自动评估结果

## 适用场景

- 对 Seurat/Scanpy 输出的 marker 数据做细胞类型自动注释
- 对注释置信度低的聚类运行 AnnotationBoost 深入分析
- 批量评测不同 LLM 在单细胞注释任务上的准确率与成本

## 场景标签

`多智能体` `模型评测` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **CASSIA** (Collaborative Agent System for Single-cell Interpretable Annotation) is a tool that enhances cell type a
> L115: **You only need one API key to use CASSIA.** We recommend OpenRouter since it provides access to most models (Open
> L204: Xie, E., Cheng, L., Shireman, J. et al. CASSIA: a multi-agent large language model for automated and interpretable

## 星数曲线

```mermaid
xychart-beta
    title "ElliotXie/CASSIA 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 110 --> 115
    line [111, 112, 113, 114, 114]
```

2026-11-25 111 → 2026-12-24 114（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `359a890b6036` · [字段定义](../../DATASET.md)*
