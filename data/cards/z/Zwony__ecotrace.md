# Zwony/ecotrace

⭐ 44 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Zwony/ecotrace) · [官网](https://ecotracelibrary.com) · 个人维护

**Python/AI/LLM 工作负载的进程级能耗与碳排放测量库**

以 Python 库与 CLI 形式提供的硬件级能耗与排放测量工具：通过 RAPL/NVML/Apple Silicon 读取遥测数据，按进程隔离统计能耗（Joules/kWh）、延迟与 gCO₂ 排放，无需后台守护进程，默认完全本地离线运行。提供函数装饰器、零改动 CLI、LangChain 回调、HuggingFace Trainer 回调与 CodeCarbon 兼容导入；支持碳预算阈值、pytest 插件与 CI 门禁（超预算退出码 1），可选接入托管 Web 仪表盘。需要 Python 3.11+。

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

- 进程级能耗/延迟/碳排放测量，支持 RAPL、NVML、Apple Silicon
- LangChain 官方集成目录收录的回调，可测每次 LLM 调用的能耗与 token
- 提供 CodeCarbon 兼容导入路径与 CLI 无代码剖析（ecotrace run）
- 碳预算守卫模式与 pytest/GitHub Action/CLI 门禁

## 适用场景

- 测量 Python 应用或训练流水线的实际能耗与碳排放
- 统计每次 LLM 调用、RAG 管线或 agent 的硬件能耗
- 在 CI 中设置碳排放预算，阻止超标回归合入
- 对比两种实现（如 Pandas vs Polars）的能耗与速度差异

## 场景标签

`LLM 可观测性` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L8: **EcoTrace is a lightweight, zero-configuration hardware profiler for Python applications, AI training pipelines, an
> L83: ### Option 3: LangChain & AI Agent Callback (LLM Profiling)
> L232: |Feature|**EcoTrace**|CodeCarbon|CarbonTracker|

## 星数曲线

```mermaid
xychart-beta
    title "Zwony/ecotrace 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-17", "2026-12-24", "2026-12-25"]
    y-axis "stars" 40 --> 45
    line [41, 42, 43, 44, 44]
```

2026-11-26 41 → 2026-12-25 44（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `27aaf326d9a8` · [字段定义](../../DATASET.md)*
