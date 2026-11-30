# fit-process-mining/ProMoAI

⭐ 79 · Python · AGPL-3.0 · 推送 2026-11-13 · [GitHub](https://github.com/fit-process-mining/ProMoAI) · [官网](https://promoai.streamlit.app) · 组织维护

**把自然语言转成流程模型的 AI 流程挖掘套件**

面向流程分析与业务流程管理场景的 AI 套件，包含两个模块：ProMoAI 从自然语言描述、XES 事件日志或 DECLARE 约束生成 BPMN/Petri 网/POWL 流程模型，并支持上传已有模型经聊天修改扩展；PMAx 是多 Agent 框架，充当虚拟流程分析师，通过生成并本地执行 Python 代码计算精确指标，只向 LLM 发送列名等元数据。提供 Streamlit 云端应用、本地运行及 pip 库安装，需 Python 3.11+ 并配置 LLM API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言/事件日志生成 BPMN、PNML、POWL 流程模型
- PMAx 多 Agent 架构（Engineer/Analyst）自动生成数据报告
- 本地执行白名单库代码计算精确指标，原始数据不出本地环境
- 支持上传已有 BPMN/Petri 网模型通过对话修改

## 适用场景

- 用自然语言快速生成 BPMN 流程模型并迭代修改
- 对 XES 事件日志提问并获得含图表的数据分析报告
- 基于 DECLARE 约束做规则驱动的流程模型发现

## 场景标签

`多智能体` `数据分析` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **ProMoAI** is an AI-powered suite for Process Mining that leverages Large Language Models (LLMs) to bridge the gap 
> L9: 1. **ProMoAI (Model Generation):** Transforms text or event logs into formal process models (BPMN/Petri nets).
> L23: - **Autonomous Reasoning:** Uses a "divide-and-conquer" architecture with specialized **Engineer** and **Analyst** 

## 星数曲线

```mermaid
xychart-beta
    title "fit-process-mining/ProMoAI 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-30"]
    y-axis "stars" 74 --> 80
    line [76, 77, 75, 77, 78, 79, 79]
```

2026-10-28 76 → 2026-11-30 79（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ac45a955af5c` · [字段定义](../../DATASET.md)*
