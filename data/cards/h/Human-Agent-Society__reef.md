# Human-Agent-Society/reef

⭐ 7,560 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**给开发者的 Agent 持续自我改进基础设施**

连接 agent 推理、反馈、训练与版本化交付的基础设施：推理端点记录每次调用与反馈，报告被转为训练样本，recipe 训练新权重或新 harness，评估通过后热更新上线且保留版本历史。支持两条学习路径：用 Slime/SGLang/vLLM 训练模型权重（需 GPU 栈），或仅凭模型 API 进化 agent 的提示词/规则/技能（GEPA 等）。以 PyPI 包 reef-infra 提供，artifact/checkpoint 依赖 git-lfs。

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

- 推理/采样/训练/评估四步闭环，支持不重启的版本热替换
- 推理端点兼容 OpenAI/Anthropic 格式（/v1/chat/completions、/v1/responses、/v1/messages）
- 双学习面：模型权重训练与 harness（提示词/规则/技能）进化
- recipe 目录按任务类型组织：TTT、SAO、SDFT、SDPO、GEPA 等

## 适用场景

- 让部署的 agent 从用户交互反馈中持续改进模型
- 不用本地 GPU，仅凭模型 API 进化 coding agent 的技能与提示词
- 对单一难题做测试时训练的开放式探索

## 场景标签

`提示工程` `强化学习` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L14: Reef is the first open-source infrastructure for continual self-improving agents.
> L45: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|
> L64: |**3&nbsp;·&nbsp;Train**|Train new weights or a new harness from the samples.|`recipe/` — recipe integration `train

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `08d2f9d3188f` · [字段定义](../../DATASET.md)*
