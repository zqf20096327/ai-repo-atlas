# vllm-project/speculators

⭐ 1,059 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vllm-project/speculators) · [官网](https://docs.vllm.ai/projects/speculators) · 组织维护

**为 vLLM 训练与部署投机解码草稿模型的统一库**

Speculators 是 vLLM 项目下的库，覆盖投机解码草稿模型的端到端流程：基于 vLLM 生成训练数据（隐藏状态）、支持单/多层草稿模型训练（含 MoE 与视觉语言模型）、以 Hugging Face 兼容格式存储草稿模型，并提供从外部研究仓库转换到标准格式的工具。训练产出的模型可通过 vllm serve 直接部署，配置写入 config.json 的 speculator_config；评测基于 AIPerf 进行接受率与加速比基准测试。安装支持 PyPI 或源码，需 Linux/macOS 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 使用 vLLM 离线生成隐藏状态训练数据，存盘供草稿模型训练
- 支持 MoE、非 MoE 与视觉语言模型的草稿模型训练
- Hugging Face 兼容格式，可转换外部研究仓库的投机解码算法
- 训练模型经 vllm serve 命令直接部署，AIPerf 评测接受率与加速比

## 适用场景

- 为大模型训练可直接部署到 vLLM 的投机解码草稿模型
- 将研究仓库中的投机解码算法转换为标准格式
- 对草稿模型做接受率与吞吐基准测试

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Speculators is a library for training speculative decoding draft models that deploy directly to LLM inference engine
> L9: Speculators standardizes this process by providing a productionized end-to-end framework to train draft models with 
> L41: - **Seamless vLLM Integration:** Built for direct deployment into vLLM, enabling low-latency, production-grade infe

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/speculators 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 975 --> 1066
    line [982, 983, 985, 988, 1008, 1011, 1017, 1020, 1022, 1023, 1025, 1026, 1029, 1031, 1032, 1033, 1035, 1041, 1044, 1046, 1047, 1050, 1059, 1059]
```

2026-12-02 982 → 2027-01-01 1,059（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a127e81da4fd` · [字段定义](../../DATASET.md)*
