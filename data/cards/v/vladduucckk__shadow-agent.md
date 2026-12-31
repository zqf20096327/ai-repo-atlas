# vladduucckk/shadow-agent

⭐ 49 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/vladduucckk/shadow-agent) · 个人维护

**给 agent 预设做影子对比与晋升决策门禁的评测 CLI**

在 CI 中对新旧两套 agent 预设（prompt/技能/工具/模型/温度）跑同一任务的结构化对比工具：primary 执行真实工具调用，shadow 的写操作以 dry-run 桩替代；diff 引擎比较计划、工具选择、风险类别、成本与升级决策，输出 PROMOTE/CANARY/HOLD/BLOCK 判定与退出码。支持单任务、批量语料、冻结轨迹反事实重放与 trace diff；内置 scripted/mock 预设可离线运行，live 路径为 OpenAI 兼容 Chat Completions 的 JSON 单步循环，需自备 preset 与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- shadow 侧 mutate 工具一律 dry-run 桩，不落盘
- diff 引擎比较决策而非文本质量：计划/工具/风险/成本/完成/升级
- 策略门禁产出 CI 判定与退出码（0=通过，2=BLOCK）
- 支持批量语料 gate 与冻结 primary trace 的反事实重放

## 适用场景

- 在晋升新 agent 预设前比对真实任务流量下的行为漂移
- CI 流水线中按策略阈值自动拦截高风险预设
- 用反事实重放低成本评估 v3 对历史任务会怎么做

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L38: A **policy gate** turns that into a CI verdict: `PROMOTE` · `CANARY` · `HOLD` · `BLOCK`
> L173: Malformed JSON fails that step. This is a thin JSON planner loop, not a full multi-agent framework — quality depen
> L388: - Live path is an OpenAI-compatible **JSON step loop**, not Autogen / LangGraph / native tool-calling.

## 星数曲线

```mermaid
xychart-beta
    title "vladduucckk/shadow-agent 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 36 --> 51
    line [37, 38, 39, 41, 40, 50, 49, 50, 49, 49]
```

2026-12-03 37 → 2026-12-31 49（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ecbab3ea3542` · [字段定义](../../DATASET.md)*
