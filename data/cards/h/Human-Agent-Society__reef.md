# Human-Agent-Society/reef

⭐ 7,615 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**让 AI agent 从使用反馈中持续自我改进的基础设施**

Reef 将 agent 拆为 harness 与模型两部分，记录每次模型调用及其反馈（测试结果、评分、用户评级），据此训练新的模型权重或演化 harness（提示词/规则/技能），并在 agent 运行中切换版本。包含推理服务、采样、训练、评估四阶段循环；权重训练需 GPU 栈（Slime/SGLang）或 Tinker，harness 演化仅需模型 API。以 PyPI 包 reef-infra 与源码方式提供， recipes 与示例不随 wheel 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录模型调用与反馈并转为训练样本的完整学习循环（推理→采样→训练→评估）
- 支持权重训练（Slime/Tinker，含 sft、LoRA 等算法）与 harness 文本演化（GEPA、ACE 等）
- 版本管理与热更新：新版本经评估后上线，agent 持续运行不中断
- 暴露 OpenAI 兼容 API（/v1/chat/completions、/v1/responses），通过 receipt 机制关联调用与反馈

## 适用场景

- 让自建 agent 在实际使用中依据评分与用户反馈持续改进
- 在无 GPU 条件下仅用模型 API 演化 agent 的规则与技能
- 对开放性难题做 test-time training 的科学探索实验

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  Infrastructure for continually self‑improving agents
> L98: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|
> L221: - Weight algorithms need the GPU training stack or Tinker. Harness methods need only a model endpoint.

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 7526 --> 7869
    line [7838, 7841, 7709, 7661, 7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7568, 7567, 7582, 7607, 7610]
```

2026-11-18 7,838 → 2026-12-17 7,610（-228）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4c267468833f` · [字段定义](../../DATASET.md)*
