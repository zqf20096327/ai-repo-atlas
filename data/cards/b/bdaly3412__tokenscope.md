# bdaly3412/tokenscope

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/bdaly3412/tokenscope) · [官网](https://benjaminbaker.dev/work/tokenscope) · 个人维护

**本地优先的 AI Agent token 用量剖析器：定位上下文浪费与缓存低效**

以只读方式剖析 AI Agent 的 token 用量、上下文膨胀与缓存行为：记录每次模型调用的元数据到本地 SQLite 台账，输出会话填充度、重复文件读取、空闲后缓存重建、按验证任务计算的成本等报告，并给出带证据强度分级的优化建议。 observe-only：不改路由、不调模型、数据不出本机。原生以 Hermes Agent 插件运行（实时记录、上下文提醒、仪表盘），也提供独立 CLI 读取 Claude Code 转录或 OTLP 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件式实时记录到本地 SQLite 台账，全部命令只读
- optimise 命令按证据强度（observed/inferred/simulated/verified）分级输出优化建议
- 支持按验证通过的任务（pass/fail）计算单位成本与回归门禁
- counterfactual/route simulate/cache-sim 等离线模拟分析，不做真实路由或调用

## 适用场景

- 排查哪个工具或文件在反复撑大 Agent 上下文
- 为 Agent 用量设预算门禁并接入 CI/cron
- 在切换模型前用记录数据离线估算成本与通过率变化

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **A local-first, open-source profiler for AI agent token usage, context waste and cache behaviour.** A token counter
> L10: **Supported agents:** Hermes Agent natively, as a plugin with live recording, a context alert and dashboard and des

## 星数曲线

```mermaid
xychart-beta
    title "bdaly3412/tokenscope 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `dac9c65d40cf` · [字段定义](../../DATASET.md)*
