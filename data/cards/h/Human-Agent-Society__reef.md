# Human-Agent-Society/reef

⭐ 7,577 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**面向开发者的持续自我改进 agent 基础设施**

Reef 将 agent 推理、反馈、学习与版本化交付连接起来的基础设施：服务请求并记录交互，匹配反馈后由 recipe（SFT、SAO、GEPA 等）产生更新，经评估后提交到版本历史并保持服务不断。支持两条学习路径——用 Slime/SGLang 训练模型权重，或在无 GPU 下仅用模型 API 进化 agent harness（提示词、规则、技能）。推理端点兼容 OpenAI/Anthropic API。安装需 git-lfs 系统包，权重训练需 GPU 栈；2026-11 重构中部分示例可能失败。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 服务/观察/生长/提交四步闭环，更新版本化发布且不中断服务
- 双学习路径：模型权重训练（Slime/SGLang）与 harness 进化（无需本地 GPU）
- 推理端点兼容 OpenAI 与 Anthropic API（/v1/chat/completions、/v1/messages）
- recipe 目录按任务类型与进化对象组织，支持自写 recipe

## 适用场景

- 让 agent 从用户交互反馈中持续学习改进模型权重
- 仅用模型 API 进化 coding agent 的提示词、规则和技能
- 科研发现类任务（可测目标的开放式难题）的 test-time training

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L14: Reef is the first open-source infrastructure for continual self-improving agents.
> L15: It connects agent inference, feedback, learning, and versioned delivery. Use it
> L45: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 7551 --> 7867
    line [7757, 7764, 7772, 7780, 7784, 7692, 7786, 7799, 7801, 7806, 7816, 7820, 7826, 7832, 7838, 7841, 7709, 7661, 7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7577]
```

2026-10-29 7,757 → 2026-12-01 7,577（-180）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6eb34f65b171` · [字段定义](../../DATASET.md)*
