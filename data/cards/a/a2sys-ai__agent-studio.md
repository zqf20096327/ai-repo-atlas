# a2sys-ai/agent-studio

⭐ 36 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/a2sys-ai/agent-studio) · [官网](https://a2sys.ai) · 组织维护

**给开发者评测与调试 AI agent 的自托管平台**

自托管的 agent 评测与改进平台：将 agent 的各 commit 跑在 benchmark 任务集上并打分，比较多次运行以区分真实提升与重复间噪声；每次试验的模型调用与工具调用均记录在 trace 中，可逐步定位失败点，并从指定步骤 fork 重跑以验证修改。提供 pi、openhands-sdk、acp 三种外部 agent 运行时接入，支持 LLM judge 打分。v0.1.0 为首个开源版本，功能可能随版本变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- benchmark 运行与评分：每个 commit 在同一任务集上运行并逐任务打分
- trace 分析：逐步跟踪每次模型调用与工具调用定位失败原因
- fork 重跑：从试验的任意步骤继续并引入单一变量验证修改
- Docker Compose 与 Kubernetes(Helm) 两种自托管安装方式

## 适用场景

- 为 agent 的每次代码改动跑 benchmark 验证是否有效
- 逐步分析失败试验的 trace 找出出错环节
- 比较多次运行判断分数差异是否超出噪声
- 统计完成任务的时间与成本

## 场景标签

`模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: Agent Studio is built to bear that weight and, over time, hand more of the workload to the agents themselves. It ru
> L41: - Agents: pick an agent runtime built into Agent Studio, or, with the `pi`, `openhands-sdk` and `acp` runtimes, add

## 星数曲线

```mermaid
xychart-beta
    title "a2sys-ai/agent-studio 星数(近 9 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 6 --> 37
    line [8, 20, 27, 29, 32, 33, 34, 35, 35]
```

2026-12-19 8 → 2027-01-02 35（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c169d40030cb` · [字段定义](../../DATASET.md)*
