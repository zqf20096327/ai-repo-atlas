# cvs-health/uqlm

⭐ 1,222 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/cvs-health/uqlm) · [官网](https://cvs-health.github.io/uqlm/latest/index.html) · 组织维护

**给开发者的 LLM 幻觉检测 Python 库：输出置信度评分**

基于不确定性量化技术检测 LLM 输出幻觉的 Python 库，提供响应级评分器，返回 0-1 之间的置信度分数。评分器分五类：黑盒（多响应一致性）、白盒（token 概率）、LLM-as-a-Judge、集成加权组合、长文本断言级评分，另有代码生成场景的 CodeGenUQ 接口，可在不执行代码的情况下预测生成代码是否功能正确。通过 LangChain Chat Model 接入任意 LLM，支持无监督开箱即用或有监督训练集成权重；长文本评分器可按置信度阈值剔除低分断言并重构响应。以 PyPI 包发布，附示例 notebook，有 JMLR/TMLR/EMNLP 论文支撑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类评分器：黑盒、白盒、LLM-as-a-Judge、集成、长文本断言级
- CodeGenUQ 无需执行代码即可预测 LLM 生成代码的功能正确性
- 集成评分器支持固定权重开箱即用或有监督训练调优
- 长文本评分支持按置信度阈值剔除断言并重构响应

## 适用场景

- 给 RAG 或对话系统的 LLM 回答打幻觉置信分
- 代码生成流水线中筛选功能可疑的生成结果
- 长文本生成后按断言置信度精简重构回答
- 训练定制化的集成不确定性评分器

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L23: UQLM is a Python library for detecting hallucinations in Large Language Model (LLM) outputs using state-of-the-art 
> L149: These combine multiple individual scorers via weighted averaging to produce more robust uncertainty estimates. The

## 星数曲线

```mermaid
xychart-beta
    title "cvs-health/uqlm 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1213 --> 1223
    line [1214, 1215, 1216, 1217, 1216, 1217, 1218, 1219, 1220, 1219, 1222, 1222]
```

2026-12-02 1,214 → 2026-12-31 1,222（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f7001efbbb76` · [字段定义](../../DATASET.md)*
