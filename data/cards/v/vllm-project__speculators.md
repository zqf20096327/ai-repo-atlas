# vllm-project/speculators

⭐ 1,050 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/vllm-project/speculators) · [官网](https://docs.vllm.ai/projects/speculators) · 组织维护

**为 vLLM 训练与存储投机解码 draft 模型的库**

Speculators 是 vLLM 项目下的 Python 库，用于训练投机解码（speculative decoding）所需的 draft 模型，并以标准化格式存储、评估后直接部署到 vLLM。投机解码用小型 draft 模型起草 token、由基座模型单次前向验证，属无损加速。库提供基于 vLLM 的离线训练数据生成、单/多层 draft 模型训练（支持 MoE 与视觉语言模型）、Hugging Face 兼容的统一格式与研究仓库转换工具，以及基于 AIPerf 的验收率与加速评估。通过 pip 安装，Linux/macOS、Python 3.11+。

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

- 基于 vLLM 的离线训练数据生成，样本落盘可复用于训练
- 支持 MoE、非 MoE 与视觉语言模型的 draft 训练，含 LiLiCorr、DFlash、DSpark 等算法
- Hugging Face 兼容的统一格式及外部研究仓库转换工具
- AIPerf 驱动的验收率/加速评估与基线吞吐扫描

## 适用场景

- 为部署在 vLLM 的基座模型训练配套的 speculator draft 模型
- 将外部投机解码研究仓库的模型转换为标准格式后部署
- 对投机解码方案做验收率与吞吐基准对比

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: Speculators is a library for training speculative decoding draft models that deploy directly to LLM inference engine
> L41: - **Seamless vLLM Integration:** Built for direct deployment into vLLM, enabling low-latency, production-grade infe

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/speculators 星数(近 25 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 972 --> 1057
    line [979, 980, 982, 983, 985, 988, 1008, 1011, 1017, 1020, 1022, 1023, 1025, 1026, 1029, 1031, 1032, 1033, 1035, 1041, 1044, 1046, 1047, 1050, 1050]
```

2026-11-29 979 → 2026-12-28 1,050（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3712db1dec77` · [字段定义](../../DATASET.md)*
