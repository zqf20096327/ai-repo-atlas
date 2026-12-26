# open-compass/GTA

⭐ 155 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/open-compass/GTA) · 组织维护

**通用工具 Agent 的基准数据集与评测套件（GTA/GTA-2）**

GTA 项目提供通用工具 Agent 的评测数据集与评测代码：GTA-Atomic 为短程原子工具调用任务，GTA-Workflow 为长程开放式工作流任务，覆盖数据分析、教育、规划、创意设计、营销、检索问答等场景，以交付物为评分对象。支持三种评测模式：基于 OpenCompass+Lagent 的默认管线、通过 wrapper 接入自定义 Agent 或 LLM 后端、以及对 Manus/Kortix/OpenClaw 类封闭系统的端到端结果评测。数据集托管于 HuggingFace 与 GitHub release，评测依赖 LMDeploy 模型服务、AgentLego 工具服务及 Serper/Mathpix API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GTA-Atomic 与 GTA-Workflow 两级基准结构
- 支持同时评测 LLM 能力与 Agent 执行框架（harness）
- 三种评测模式：OpenCompass 管线、自定义接入、端到端结果评测
- 任务来自 Agent 平台（Manus、Kortix 等）与 Reddit/Stack Exchange 真实用户需求

## 适用场景

- 为工具调用 Agent 跑长程工作流基准并上榜对比
- 把自研 Agent 框架接入统一评测管线
- 对无法集成的封闭 Agent 产品做最终结果评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: GTA-2 is a benchmark and evaluation kit for **General Tool Agents**, designed to bridge **atomic tool-use evaluatio
> L32: - **Default OpenCompass-based evaluation.**

## 星数曲线

```mermaid
xychart-beta
    title "open-compass/GTA 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 152 --> 156
    line [153, 154, 153, 154, 155, 154, 155, 154, 155, 155]
```

2026-11-27 153 → 2026-12-26 155（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 low · 依据 README sha `4528a564a8b2` · [字段定义](../../DATASET.md)*
