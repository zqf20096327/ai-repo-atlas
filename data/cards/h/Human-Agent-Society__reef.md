# Human-Agent-Society/reef

⭐ 7,560 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**给持续自我改进的 agent 提供推理、反馈、训练与版本化发布的基础设施**

Reef 是面向持续自我改进 agent 的开源基础设施，串联 agent 推理、反馈记录、学习更新与版本化交付四步循环：服务请求并记录交互，将反馈匹配为样本，由 recipe 产生更新，经评估后提交到版本历史并在线切换快照。支持两条学习路径：用 Slime/SGLang 等训练模型权重（需 GPU 栈），或仅凭模型端点进化 agent 的 harness（prompts、规则、技能）。推理端点兼容 OpenAI 与 Anthropic 请求格式，recipe 按 SFT、GEPA、SAO 等任务类型组织，附带教程与基准结果页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Serve→Observe→Grow→Commit 四步学习循环与版本化快照发布
- 推理端点兼容 OpenAI/Anthropic 格式（/v1/chat/completions、/v1/responses、/v1/messages）
- 两条学习路径：权重训练（GPU 栈）与 harness 进化（仅需模型端点）
- recipe 目录按任务类型组织，含 SFT、GEPA、SAO、SDFT、TTT 等

## 适用场景

- 让部署的 agent 在使用中根据反馈持续更新模型权重
- 不用本地 GPU，通过评分反馈迭代优化 coding agent 的提示词与技能
- 在开放探索类科学任务上做 test-time training 并评估候选更新
- 将训练产出的版本无缝接管线上推理流量

## 场景标签

`提示工程` `强化学习` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L14: Reef is the first open-source infrastructure for continual self-improving agents.
> L16: to train model weights with Slime and SGLang, or improve an agent's harness, including its prompts, rules, and skil
> L45: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 7532 --> 7869
    line [7780, 7784, 7692, 7786, 7799, 7801, 7806, 7816, 7820, 7826, 7832, 7838, 7841, 7709, 7661, 7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7560]
```

2026-11-01 7,780 → 2026-12-04 7,560（-220）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `38debda16a88` · [字段定义](../../DATASET.md)*
