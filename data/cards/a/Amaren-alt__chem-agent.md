# Amaren-alt/chem-agent

⭐ 6 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Amaren-alt/chem-agent) · [官网](https://chem-agent-fmwcwv7qypbjctjdk3ran3.streamlit.app/) · 个人维护 · 中文 README

**化学问答 AI Agent 与三层确定性评测基准，面向化学/药物研发者**

仓库交付一个面向药物化学与实验安全的垂类 Agent：挂载 8 个基于 RDKit/PubChem 的确定性化学工具（SMILES 校验、理化性质、产率、PAINS 筛查、GHS 分级等），并配套 92 题零 InChIKey-14 泄漏评测集、三层评测底座、工具增强型裁判、ProvenanceGuard 运行护栏与推理期自检。提供 Streamlit 网页 Demo，前三大模式离线免 API Key 运行；智能问答需配置 DEEPSEEK_API_KEY。安装依赖 Python 3.12+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个确定性化学工具覆盖 SMILES 校验、Lipinski/QED、PAINS 筛查与 GHS 分级
- 92 题防泄漏评测集与 160 条离线测试，带自动化完整性门禁
- 工具增强型裁判（5 个只读校验原语）与三层评测统计底座
- ProvenanceGuard 来源追踪护栏与推理期双轨强检自检

## 适用场景

- 对分子做理化性质、类药性与安全分级的本地体检
- 评测和比较不同大模型在化学问答上的幻觉与可靠性
- 交互回放并复算典型模型翻车案例（Badcase 实验室）
- 为化学垂类 Agent 构建防泄漏的评测流程

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3: **面向药物化学与实验安全的垂类 AI Agent 及三层确定性评测闭环**
> L20: 仓库交付 **8 个确定性化学工具**、**92 题零 `InChIKey-14` 重合评测集**（另含 6 个离线故障注入场景）、**双分制统计评测底座（`rubric_v1.0`）**、**5 个只读校验原语驱动的工具增强型裁
> L117: - **工具直测（免 Key）**：分子体检（Lipinski / QED / PAINS / 盐型预警）、互变异构相似度对照、4 位小数反应产率与 PubChem GHS 安全检索。

## 星数曲线

```mermaid
xychart-beta
    title "Amaren-alt/chem-agent 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-31 5 → 2027-01-02 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `181698036420` · [字段定义](../../DATASET.md)*
