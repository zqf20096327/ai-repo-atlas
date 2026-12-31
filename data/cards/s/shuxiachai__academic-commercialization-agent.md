# shuxiachai/academic-commercialization-agent

⭐ 808 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/shuxiachai/academic-commercialization-agent) · [官网](https://academic-agent.cc) · 个人维护 · 中文 README

**把研究论文转成带引证的产业化/技术转移评估报告的多智能体工具**

面向技术转移办公室、研究者等用户的评估工具：输入研究主题或论文 PDF，经确定性检索校验冻结证据源后，由六个 LLM 阶段（三个证据专家并行、Writer/Reviewer/Scorer 串行）推理，产出覆盖 TRL、MRL、专利强度、市场可及性与证据置信度的评分卡，加权总分由代码而非模型计算。支持中断恢复（checkpoint）、付费请求回执、Markdown/PDF 导出与运行对比。声明仅用于研究分诊，不构成法律/投资尽调。基于 CrewAI + FastAPI，附公开基准协议与留出集结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先检索校验冻结证据源、后 LLM 推理的六阶段流水线，加权评分由代码计算
- 中断运行从已校验 checkpoint 恢复为新关联运行，付费请求有 24 小时回执
- 公开基准：10 主题 × 3 次运行、留出集检查、90 格拓扑消融等实验协议入库
- BYOK 模式：用户自带 LLM 与 Tavily/Serper 搜索 key

## 适用场景

- 技术转移办公室决定是否许可某项技术前生成分诊评估
- 对研究主题快速获得带引证的 TRL 与专利图景报告
- 对比两次运行的评分卡差异

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Paper in, cited commercialization triage out.** A multi-agent LLM pipeline
> L70: - Deterministic code retrieves and validates sources first; six LLM stages
> L242: uv run uvicorn api.main:app --reload

## 星数曲线

```mermaid
xychart-beta
    title "shuxiachai/academic-commercialization-agent 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 586 --> 880
    line [812, 813, 815, 810, 811, 785, 789, 790, 856, 840, 835, 839, 615, 610, 612, 615, 630, 651, 645, 668, 695, 715, 728, 808]
```

2026-12-01 812 → 2026-12-31 808（-4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6f75d05c0fd9` · [字段定义](../../DATASET.md)*
