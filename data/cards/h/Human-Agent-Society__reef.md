# Human-Agent-Society/reef

⭐ 7,554 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**让 agent 从使用反馈中持续自我改进的推理训练基础设施**

Reef 位于 agent 与模型之间，作为中间层服务流量：记录每次模型调用及其反馈（测试结果、评分、用户评价），将反馈转为训练样本，训练新的模型权重或 agent harness（提示词、规则、技能），经评估后切换服务版本且保持在线。学习循环含推理、采样、训练、评估四步。支持权重训练（GPU + Slime/SGLang 或 Tinker）与无 GPU 的 harness 演化（仅需模型 API）。uv 或 PyPI 安装，权重训练需 GPU 镜像。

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

- 记录模型调用与反馈并转化为训练样本的四步学习循环
- 权重训练（Slime/SGLang/Tinker）与 harness 演化（GEPA 等）两条路径
- 版本管理与热切换：新版本经评估上线且服务不中断
- OpenAI 兼容接口，客户端无需改动即可接入

## 适用场景

- 让线上 agent 从用户交互中持续改进模型权重
- 仅用模型 API 演化 coding agent 的技能与提示词
- 在科学发现任务上做 test-time training
- 管理训练产物的多版本发布与回滚

## 场景标签

`强化学习` `提示工程` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L14: Reef sits between your agent and its model. It records each model call and the feedback on it, such as a test resul
> L96: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|
> L246: 5. Connect an agent: any OpenAI-compatible client, the Python client, or a coding agent such as Claude Code, Codex

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 7526 --> 7869
    line [7692, 7786, 7799, 7801, 7806, 7816, 7820, 7826, 7832, 7838, 7841, 7709, 7661, 7649, 7643, 7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554]
```

2026-11-07 7,692 → 2026-12-07 7,554（-138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9911d8e31250` · [字段定义](../../DATASET.md)*
