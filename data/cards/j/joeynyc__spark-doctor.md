# joeynyc/spark-doctor

⭐ 169 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/joeynyc/spark-doctor) · 个人维护

**DGX Spark 本地诊断 CLI：定位 GPU/内存/Docker/推理后端问题**

面向 NVIDIA DGX Spark (GB10) 设备的只读诊断命令行工具：一条命令采集系统、GPU、内存、Docker、运行时、网络与推理配方数据，应用 DGX Spark 专属规则后输出问题原因与下一步建议，并生成默认匿名化的报告（JSON/Markdown）。检测项涵盖低功耗卡死、UMA 内存压力、热关机风险、CUDA 12 wheel 不匹配、Docker 运行时配置、OOM/Xid 错误及 vLLM 等配方校验。不做自动修复、不装包、不改系统。需 Python 3.11+，从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单命令采集分散在 nvidia-smi/PSI/dmesg/docker info 的故障信号并给出诊断
- 检测 CUDA 13/SM_121 wheel 不匹配、UMA 内存压力、热风险、Docker 运行时问题
- 校验 vLLM 等 tensor-parallel 配方的 GPU 数、arm64 兼容性与内存预算
- 只读设计：无遥测、无自动修复，报告默认匿名化并脱敏凭据

## 适用场景

- 我的 DGX Spark 推理时卡住，想快速定位是功耗、内存还是热的问题
- 部署 vLLM/Ollama 配方前检查 tensor-parallel 与内存预算是否合理
- 生成脱敏报告到论坛求助时附上证据

## 场景标签

 · 领域:硬件诊断/本地 LLM 运维

## 证据(README 行号)

> L3: Local diagnostic CLI for NVIDIA DGX Spark. Collects system, GPU, memory, Docker, runtime, network, and recipe data, 
> L67: Recipe validator checks tensor-parallel vs GPU count, container image registry (an image must be a known repository
> L15: Spark Doctor collects those signals in one command, applies DGX Spark-specific rules, and tells you the likely caus

## 星数曲线

```mermaid
xychart-beta
    title "joeynyc/spark-doctor 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 165 --> 170
    line [166, 168, 169, 169]
```

2026-12-03 166 → 2027-01-02 169（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `c07d43011d43` · [字段定义](../../DATASET.md)*
