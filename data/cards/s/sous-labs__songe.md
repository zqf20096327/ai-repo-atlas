# sous-labs/songe

⭐ 1,258 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/sous-labs/songe) · [官网](https://souslabs.ai/songe) · 组织维护

**利用空闲算力在本地微调你自己模型的训练引擎**

Songe 以 OpenAI 兼容代理的形式位于本地 agent 与本地模型服务之间，记录对话；在 agent 空闲时从对话中提取教训、生成练习场景，通过 on-policy 自蒸馏训练 LoRA 适配器，新版本仅在自身对话检验优于现版本时启用。支持 Quick Dream（改写指令）与 Deep Dream（训练适配器）两种模式，可一键回滚。可选的 Frontier distillation 通过 OpenAI 兼容 API 或 Claude Code/Codex 登录调用云模型写参考答案与评审，默认关闭、有夜间预算上限、密钥脱敏。无 GPU 时仅代理与记录、不训练。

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

- OpenAI 兼容代理记录 agent 对话，空闲时训练 LoRA 适配器
- 自蒸馏训练流水线：教训→练习场景→训练→自检→仅在更优时启用
- 支持 vLLM/llama.cpp/mlx-lm 加载适配器，LM Studio/Ollama 获取合并副本
- 可选 Frontier distillation：云模型辅助训练，默认关闭且限额

## 适用场景

- 让本地代码 agent 在夜间空闲时段自动从我的纠错中学习
- 训练后用我自己的对话检验新版本并随时回滚
- 为接入 vLLM 或 llama.cpp 的本地模型持续产出 LoRA 适配器

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L25: Songe is a training engine for the model you already run locally. It sits
> L30: than the version in use. vLLM, llama.cpp and mlx-lm load the adapter beside
> L121: |Agents|opencode and pi (set up for you); any OpenAI-compatible tool|opencode, pi|

## 星数曲线

```mermaid
xychart-beta
    title "sous-labs/songe 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 40 --> 1368
    line [150, 217, 311, 856, 904, 927, 932, 1104, 1205, 1242, 1258]
```

2026-11-22 150 → 2026-12-04 1,258（+1,108）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `fe4a287bb1b0` · [字段定义](../../DATASET.md)*
