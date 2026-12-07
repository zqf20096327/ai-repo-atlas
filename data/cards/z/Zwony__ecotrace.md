# Zwony/ecotrace

⭐ 42 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Zwony/ecotrace) · [官网](https://ecotracelibrary.com) · 个人维护

**为 Python 应用与 LLM 流水线测量能耗与碳足迹的插桩库**

面向 Python 应用、AI 训练与 LLM 工作负载的进程级能耗与碳排放测量库：通过 RAPL/NVML/Apple Silicon 硬件遥测输出焦耳/kWh、延迟与 gCO2，无需后台守护进程，默认完全本地离线运行。提供函数装饰器、零改码 CLI、LangChain/HuggingFace 回调、A/B 比较、碳预算门禁、pytest 插件与 GitHub Action；支持 Prometheus Pushgateway、Markdown/HTML 报告导出，可选接入托管 Web 仪表盘。要求 Python 3.11+。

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

- 进程级硬件遥测（RAPL/NVML/Apple Silicon），零配置零 API key 本地离线运行
- LangChain 回调测量每次 LLM 调用/RAG/Agent 的能耗与 token 消耗
- 碳预算与 CI/CD 门禁：超预算时以退出码 1 阻断合并
- 兼容 CodeCarbon 的 EmissionsTracker 导入替换

## 适用场景

- 测量 LLM 推理与 RAG 流水线每次调用的能耗和碳排放
- 在 CI 中设置碳预算，防止高碳排放回归合入
- 对比两种算法/库实现的能耗与执行速度
- 在 HuggingFace Trainer 中逐步记录训练排放

## 场景标签

 · 领域:开发者工具/绿色计算与可观测性

## 证据(README 行号)

> L8: **EcoTrace is a lightweight, zero-configuration hardware profiler for Python applications, AI training pipelines, an
> L10: Hardware-Level Telemetry (RAPL / NVML / Apple Silicon) • Process-Scoped Isolation • Native LLM & LangChain Callback
> L80: ### Option 3: LangChain & AI Agent Callback (LLM Profiling)

## 星数曲线

```mermaid
xychart-beta
    title "Zwony/ecotrace 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-30", "2026-12-07"]
    y-axis "stars" 34 --> 43
    line [35, 37, 38, 40, 41, 42, 42]
```

2026-11-02 35 → 2026-12-07 42（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `178bccd276f1` · [字段定义](../../DATASET.md)*
