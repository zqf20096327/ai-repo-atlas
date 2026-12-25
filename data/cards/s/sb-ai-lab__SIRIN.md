# sb-ai-lab/SIRIN

⭐ 63 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/sb-ai-lab/SIRIN) · [官网](https://hf.co/spaces/parchiev/SIRIN) · 组织维护

**检测 LLM 幻觉与问题可答性的 Python 库**

以 Python 库形式提供，针对使用 LLM 的系统检测上下文不一致：一是幻觉检测，判断输出是否与给定上下文矛盾或无支撑；二是问题可答性检测，判断问题能否基于上下文回答（可用于 RAG 前置过滤）。两种任务均支持序列级与 token 级粒度、二/三分类模式，提供 probing、llm-as-a-judge、不确定性量化三类检测范式，配合 Hydra YAML 配置的训练评估流水线；支持 ContextSplitter 长上下文分段聚合与 target approximation 无标签数据自动生成代理标签；附带 Streamlit UI，白盒 HuggingFace 与黑盒 API 双推理后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 幻觉检测与问题可答性检测双任务共用同一套检测基础设施
- 序列级与 token 级两种粒度，可定位具体幻觉片段
- 三类检测范式：probing 分类器、judge 微调适配器、不确定性量化
- ContextSplitter 支持字符/句子/段落/Langchain 分块及 max/min/mean/vote 聚合

## 适用场景

- 评估 LLM 输出中与来源材料矛盾或无支撑的内容
- 在 RAG 系统中过滤不可回答的问题
- 对无标注或含噪数据自动生成代理标签以训练检测器
- 在长上下文中分段定位不一致内容

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: SIRIN is a Python library for detecting and analyzing contextual inconsistencies in systems that use LLMs. The libr
> L13: Both tasks are supported at **sequence-level** and **token-level** granularities, enabling researchers and practiti
> L54: - **Query Answerability Detection** (`DetectionTaskType.QUERY_ANSWERABILITY`): Determines whether a given prompt/qu

## 星数曲线

```mermaid
xychart-beta
    title "sb-ai-lab/SIRIN 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-16", "2026-12-25"]
    y-axis "stars" 62 --> 66
    line [64, 65, 64, 63, 63]
```

2026-11-26 64 → 2026-12-25 63（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `39b9f7b42397` · [字段定义](../../DATASET.md)*
