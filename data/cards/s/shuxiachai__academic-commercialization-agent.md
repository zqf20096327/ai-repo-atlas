# shuxiachai/academic-commercialization-agent

⭐ 811 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/shuxiachai/academic-commercialization-agent) · [官网](https://academic-agent.cc) · 个人维护 · 中文 README

**把研究论文转成带引用的商业化/技术转移评估报告**

基于 CrewAI 与 FastAPI 的多智能体流水线：提交研究主题或论文 PDF 后，先由确定性代码检索、验证并冻结来源，再由六个 LLM 阶段基于该证据登记表推理，输出 TRL、MRL、专利、市场与证据信心的评分卡，加权总分由代码而非模型计算，报告附引用。支持断点续跑、付费请求回执（24 小时内恢复）、Markdown/PDF 导出与双运行对比。作者声明其结果仅用于研究筛选，不构成尽调。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性检索与来源冻结在前，六阶段 LLM 推理在后，加权评分由代码计算
- 中断运行可从校验点恢复为新关联运行，付费请求带持久回执
- 仓库内公开基准协议与实测结果（10 主题 × 3 次重复及留出集检验）
- 评分卡覆盖 TRL、MRL、专利强度、市场可及性与证据信心

## 适用场景

- 技术转移办公室决定是否许可某项研究成果
- 对研究主题做带引用的初步商业化筛选
- 对比不同运行/模型的评估结果差异

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Paper in, cited commercialization triage out.** A multi-agent LLM pipeline
> L67: - Deterministic code retrieves and validates sources first; six LLM stages
> L119: |Delivery|FastAPI, vanilla HTML/CSS/ES modules, Docker and Railway; one application replica|

## 星数曲线

```mermaid
xychart-beta
    title "shuxiachai/academic-commercialization-agent 星数(近 19 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 768 --> 823
    line [773, 774, 772, 795, 800, 802, 805, 773, 809, 811, 812, 811, 813, 814, 817, 819, 810, 811, 811]
```

2026-10-27 773 → 2026-11-29 811（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c338f1b9e330` · [字段定义](../../DATASET.md)*
