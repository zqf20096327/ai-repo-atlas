# sous-labs/songe

⭐ 1,362 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/sous-labs/songe) · [官网](https://souslabs.ai/songe) · 组织维护

**利用闲置 GPU 在本地微调你本地模型的训练引擎**

Songe 以 OpenAI 兼容代理形式部署在 agent 与本地模型服务之间，记录对话并从中提取教训；在 agent 空闲时用自蒸馏训练 LoRA 适配器，新版本经自有对话检验胜出后才启用，可一键回退。支持 Quick Dream（把偏好写入指令）与 Deep Dream（真正训练）两种模式；可选 Frontier distillation 调用云端模型辅助训练，默认关闭、设夜间预算、密钥脱敏。无 GPU 时仅代理与记录不训练。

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

- OpenAI 兼容代理记录 agent 对话，空闲时段训练 LoRA
- 自蒸馏流程：教训→练习场景→训练→自检→仅在更优时启用
- 支持 vLLM/llama.cpp/mlx-lm 旁载适配器，LM Studio/Ollama 载入合并副本
- X-Songe-Learn 头与 #nolearn 标记可让对话不被记录

## 适用场景

- 让 coding agent 在夜间用闲置算力学习我的纠正与偏好
- 为本地模型持续微调 LoRA 而不上传任何对话
- 在 LM Studio/vLLM 等本地服务旁无损试用新版本

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L31: Songe is a training engine for the model you already run locally. It sits
> L33: records what happened. While the agent is idle, it fine-tunes a LoRA adapter
> L36: than the version in use. vLLM, llama.cpp and mlx-lm load the adapter beside

## 星数曲线

```mermaid
xychart-beta
    title "sous-labs/songe 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 206 --> 1467
    line [311, 856, 904, 927, 932, 1104, 1205, 1242, 1258, 1269, 1275, 1281, 1289, 1306, 1313, 1316, 1321, 1327, 1337, 1342, 1348, 1351, 1353, 1355, 1358, 1360, 1362]
```

2026-11-25 311 → 2026-12-24 1,362（+1,051）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `93af636ef3dd` · [字段定义](../../DATASET.md)*
