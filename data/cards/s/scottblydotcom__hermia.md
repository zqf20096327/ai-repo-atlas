# scottblydotcom/hermia

⭐ 14 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/scottblydotcom/hermia) · 个人维护

**对本地 LLM 推理栈做结构化安全行为评测的工具**

Hermia 对本地 Ollama 模型运行结构化行为评测，覆盖安全、推理、工具调用等 8 个维度，结果映射到 OWASP LLM Top 10、MITRE ATLAS、CSA MAESTRO、NIST AI RMF 框架。评测用固定采样参数保证编排确定性，TUI 实时展示结果与系统指标，fleet 模式可并发评测多台主机并对比 CUDA 与 Metal 等 GPU 平台。默认路径无需云端 API key、数据不出本机；LLM-as-judge 评分计划在 v0.3 提供，Windows 客户端暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 评测结果映射 OWASP LLM Top 10、MITRE ATLAS、CSA MAESTRO、NIST AI RMF 四个框架
- fleet 模式从 YAML 并发评测多台 Ollama 主机，支持跨硬件对比
- 评测期间采集 CPU/RAM/GPU/VRAM/tokens-per-sec 系统指标与冷加载耗时
- 提供 TUI 与无头 CLI 两种运行方式，结果输出 JSONL/CSV，可导出 Postgres

## 适用场景

- 部署前验证模型在自家推理栈上的安全行为（注入抵抗、系统提示词泄露等）
- ROCm/CUDA 驱动或运行时更新后做回归检测
- 在本地推理机群上对比不同硬件平台的测试结果差异
- 本地部署、不向外发送数据的模型安全评估

## 场景标签

`模型评测` `网络安全` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L8: Structured behavioral eval for local LLMs. The model binary is not the unit of analysis — the inference stack is.
> L20: Hermia runs structured behavioral evaluation against local Ollama models and scores results
> L31: `temperature=0`, `seed=42` — and fixed message construction) against Ollama-compatible

## 星数曲线

```mermaid
xychart-beta
    title "scottblydotcom/hermia 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `962c20d81620` · [字段定义](../../DATASET.md)*
