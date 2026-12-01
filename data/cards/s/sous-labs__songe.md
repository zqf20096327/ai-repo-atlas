# sous-labs/songe

⭐ 1,104 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/sous-labs/songe) · [官网](https://souslabs.ai/songe) · 组织维护

**利用闲置算力为本地模型自动微调 LoRA 的训练引擎**

以 OpenAI 兼容代理的形式插在编码 agent 与本地模型服务之间，记录对话；agent 闲置时把纠正与偏好整理成 lessons，生成练习场景，通过自蒸馏训练 LoRA 适配器，并在自己的对话上检验，仅在优于现用版本时启用。支持 vLLM、llama.cpp、mlx-lm 旁挂适配器，LM Studio 与 Ollama 走合并副本；默认全部留在本机，云学习为可选开启。无 GPU 时仅做代理与记录，不训练。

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

- OpenAI 兼容代理记录对话，闲置时段自动训练 LoRA
- Quick Dream 注入偏好 / Deep Dream 自蒸馏训练，两档模式
- 新版本仅在自有对话检验胜出后启用，支持一键回退
- 无账号、无遥测，数据默认留在本机，云端为可选

## 适用场景

- 让本地编码 agent 在我不用电脑时自己学习我的偏好
- 把日常纠正沉淀为模型适配器而不上传数据
- 无 GPU 机器上先用代理记录，之后有 GPU 再训练

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L18: Songe is a training engine for the model you already run locally. It sits
> L20: records what happened. While the agent is idle, it fine-tunes a LoRA adapter
> L109: |Model servers|LM Studio, vLLM, Ollama, llama.cpp, mlx-lm|LM Studio (macOS), vLLM (Linux)|

## 星数曲线

```mermaid
xychart-beta
    title "sous-labs/songe 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 55 --> 1199
    line [150, 217, 311, 856, 904, 927, 932, 1104, 1104]
```

2026-11-22 150 → 2026-12-01 1,104（+954）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c7518be4c738` · [字段定义](../../DATASET.md)*
