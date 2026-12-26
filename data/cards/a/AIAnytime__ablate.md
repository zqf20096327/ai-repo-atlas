# AIAnytime/ablate

⭐ 21 · HTML · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/AIAnytime/ablate) · [官网](https://aianytime.github.io/ablate/) · 个人维护

**对开源 LLM 做拒绝方向消融的本地工具包与聊天应用**

面向机制可解释性与安全研究的 Python 工具包：在残差流中定位中介拒绝行为的线性方向，通过运行时 forward hook 或权重正交化将其移除，并内置 KL 散度引导的 Optuna 搜索以平衡拒绝移除与能力损伤，附带关键词/LLM 评判器评估流程与一键推送 HuggingFace Hub。同时提供本地聊天应用（SQLite 存储、无遥测）与实验性终端编码 agent。面向小型开源模型（GPT-2、SmolLM2、TinyLlama、Qwen 小型号等），可在笔记本 CPU/GPU 或 Colab T4 上运行。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 残差流方向提取与运行时 hook / 权重正交化两种消融方式
- KL 引导的 Optuna 搜索自动调参（方向层、α、层带）
- 可插拔评判器：KeywordJudge、LLMJudge、HFClassifierJudge
- 本地聊天应用含 OpenAI 兼容 API 与自托管模型接入（vLLM/llama.cpp/Ollama/LM Studio）

## 适用场景

- 研究安全行为在模型内部如何被表示及其鲁棒性
- 对小型开源模型做拒绝方向的定位与消融实验
- 本地离线运行无云端依赖的聊天应用
- 用 HarmBench 加 LLM 评判器做消融前后对比评估

## 场景标签

`科研工具` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L30: `ablate` finds the linear direction in a transformer's residual stream that
> L135: Three ways in (browser UI, CLI, Python API), one `Ablator` pipeline, no training.
> L211: Runs on CUDA, Apple MPS, or CPU (auto-detected). Tiny models (≤1B) run fine on a

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/ablate 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 22
    line [10, 11, 12, 13, 14, 16, 17, 18, 19, 20, 21, 21]
```

2026-11-27 10 → 2026-12-26 21（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ea9b1f751434` · [字段定义](../../DATASET.md)*
