# strands-labs/strands-decider

⭐ 1,390 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/strands-labs/strands-decider) · [官网](https://strandsagents.com/docs/labs/) · 组织维护

**给 agent 工作流提供快速选项决策与打分的决策模型**

Strands Decider 是一类被称为 decision model（system one）的模型：与可生成任意文本的 LLM 不同，它在给定选项间做选择、按量表打分，每次决策附带校准置信度。模型基于 Qwen3.5 或 Gemma 4 基座，单次前向传播、无文本生成，选项来自请求本身，新增类别无需重新训练。以 pip 包提供 CLI（ask）与 HTTP 服务（serve），支持 24 GB GPU 到 CPU 多档设备，v2 模型支持 32,768-token 上下文与图像输入，可在 SageMaker、Lambda 等环境部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种问题类型：choice（选项）、noul（是否）、score（量表）
- 每个决策输出校准置信度，高置信答案约 95% 正确
- 单次前向传播无生成，选项由请求给出，加类别不需重训
- v2 模型支持 32,768-token 上下文与图像输入

## 适用场景

- 为 agent 工作流中的分支决策（如工单分派给哪个团队）做快速选择
- 对文本情绪/紧迫度等按量表打分并获取置信度
- 本地或服务端部署后通过 HTTP 供其他服务调用决策

## 场景标签

 · 领域:AI 基础设施/模型

## 证据(README 行号)

> L26: Strands decider is one of a new class of **decision models**, or "system one" models. Unlike an
> L29: and traditional classification models: it is a general-purpose classification and scoring
> L32: agentic workflows built with the Strands Agents SDK.

## 星数曲线

```mermaid
xychart-beta
    title "strands-labs/strands-decider 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1240 --> 1403
    line [1253, 1264, 1294, 1298, 1305, 1308, 1313, 1317, 1324, 1332, 1335, 1339, 1347, 1355, 1357, 1363, 1366, 1367, 1373, 1375, 1381, 1382, 1383, 1384, 1387, 1390]
```

2026-11-24 1,253 → 2026-12-23 1,390（+137）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `58e43d9644aa` · [字段定义](../../DATASET.md)*
