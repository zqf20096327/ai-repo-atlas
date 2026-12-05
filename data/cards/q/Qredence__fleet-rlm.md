# Qredence/fleet-rlm

⭐ 54 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Qredence/fleet-rlm) · [官网](https://docs.qredence.ai/fleet-rlm/overview) · 组织维护

**基于 DSPy RLM 的递归 AI agent 工作区，用沙箱跑代码分析大文件**

由 FastAPI 后端与 React 前端组成的工作区应用：不将大文件塞入提示窗口，而是把上传的 CSV/Excel/PDF/代码存入每会话持久工作区，让 agent 编写并运行 Python 完成分析与交叉核对，通过递归子代理分解任务，并跨会话维护长期记忆。状态由 Neon Postgres 与对象存储承载，执行在 Daytona microVM 沙箱内隔离运行，支持 dspy.GEPA 离线编译与 MLflow 追踪。面向需要程序化长上下文处理的开发者与团队自部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件存工作区+沙箱跑 Python 的程序化长上下文方案（支持至 100 MiB 上传）
- 递归子代理（spawn_agent）与 map-reduce 式 llm_query_batched，可配置递归深度与调用预算
- 4 层记忆体系：执行上下文/回合历史/全文检索记忆/版本化编译程序，低置信记忆需人工审核
- @skill 渐进披露技能目录，可安装生成的 SKILL.md 跨会话复用

## 适用场景

- 上传大型数据集或 PDF，让 agent 在沙箱中分析并生成可下载产物
- 把复杂任务拆成并发子代理运行并实时查看嵌套执行轨迹
- 跨会话积累与审核长期记忆，离线优化编译 agent 程序

## 场景标签

`Agent 记忆` `数据分析` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Fleet-RLM** is a stateless, recursive AI agent workspace powered by **DSPy 3.5 (`dspy.RLM`)**, isolated **Daytona*
> L96: |**DSPy**|`dspy==3.5.0`|`dspy.RLM`, `dspy.Flex`, `dspy.History`, `dspy.GEPA`, `ReAnchor`, `Noul`/`Choice`|
> L97: |**Daytona**|`daytona[otel]==2.1.0` (`.v2`)|Linux microVMs and one streamed Python worker per RLM invocation|

## 星数曲线

```mermaid
xychart-beta
    title "Qredence/fleet-rlm 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-05"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-11-02 53 → 2026-12-05 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `821f87a18e1f` · [字段定义](../../DATASET.md)*
