# Human-Agent-Society/reef

⭐ 7,554 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**面向 agent 构建者的持续自我改进基础设施：记录调用与反馈并训练新版本**

Reef 将 agent 视为 harness 与模型的组合，提供推理服务、记录与训练的闭环基础设施：推理层记录每次模型调用及其反馈（测试结果、评分、用户评价），sample 步骤将报告转为训练样本，train 生成新模型权重或新 harness（提示、规则、技能），evaluate 决定是否上线新版本并保留全部版本历史。模型权重训练需 GPU 栈（Slime/SGLang）或 Tinker，harness 进化仅需模型 API 与无 GPU。提供 PyPI 包与源码安装。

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

- 四步学习闭环：inference 记录调用、sample 生成样本、train 产出权重或 harness、evaluate 决定上线版本
- 可进化 harness（提示、规则、技能文件树）而无需训练 GPU
- 训练期间持续服务，支持流量分配与版本管理
- 配方目录覆盖权重配方（SFT/SDFT/GEPA 等）与 harness 配方

## 适用场景

- 让自建 agent 从真实用户使用中持续改进
- 在自有 GPU 上训练或用 Tinker 更新 agent 模型权重
- 仅用模型 API 进化编码 agent 的提示与技能
- 科学发现问题上的测试时训练实验

## 场景标签

`强化学习` `微调` · 领域:训练与推理

## 证据(README 行号)

> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L17: From that feedback it trains a new version of the model weights or of the harness (its prompts, rules and skills), 
> L98: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 25 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 7526 --> 7869
    line [7786, 7799, 7801, 7806, 7816, 7820, 7826, 7832, 7838, 7841, 7709, 7661, 7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7554]
```

2026-11-08 7,786 → 2026-12-08 7,554（-232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6e8dfab9119e` · [字段定义](../../DATASET.md)*
