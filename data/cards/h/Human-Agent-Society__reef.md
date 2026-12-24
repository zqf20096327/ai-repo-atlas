# Human-Agent-Society/reef

⭐ 7,623 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Human-Agent-Society/reef) · [官网](https://reefinfra.ai) · 组织维护 · 中文 README

**让 agent 从使用反馈中持续自我改进的训练与服务基础设施**

Reef 把 agent 视为 harness 与模型的组合，记录每次模型调用及其反馈（测试结果、评分、用户评价），据此训练新模型权重或演化 harness（提示词、规则、技能），并在 agent 持续运行时切换到选定版本。学习循环含 inference/sample/train/evaluate 四步；权重训练可用 Slime+SGLang 或 Tinker，harness 演化仅需模型 API 与 Docker，无 GPU 也可运行。以 Python 包 reef-infra 发布，recipe 以 Docker 容器按轮次执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录模型调用与反馈（receipt 机制），转化为训练样本
- 支持权重训练（Slime/SGLang/Tinker）与无 GPU 的 harness 演化（GEPA 等）
- 版本管理与快照，新版本评估通过后切换服务且不中断
- 通过 OpenAI 兼容 API（/v1/chat/completions、/v1/responses）服务流量

## 适用场景

- 让生产环境中的 agent 从用户反馈里持续训练改进
- 用模型 API 优化编码 agent 的技能与规则而无 GPU
- 在自有 GPU 上对特定任务做模型权重持续训练
- 做 test-time training 类的科学发现实验

## 场景标签

`提示工程` `强化学习` `微调` · 领域:Agent 开发

## 证据(README 行号)

> L14: An AI agent is a harness and a model. Reef encompasses both. It records each model call and the feedback on it, suc
> L107: |Ability|Inference engine (vLLM, SGLang, …)|RL training framework (Slime, veRL, AReaL, …)|**Reef**|
> L20: **Who it is for:** people who build or study agents and want them to improve from their own use. Train weights on

## 星数曲线

```mermaid
xychart-beta
    title "Human-Agent-Society/reef 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7546 --> 7644
    line [7636, 7623, 7618, 7611, 7588, 7577, 7572, 7560, 7559, 7554, 7562, 7568, 7567, 7582, 7607, 7610, 7615, 7617, 7614, 7615, 7617, 7623]
```

2026-11-25 7,636 → 2026-12-24 7,623（-13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d9679c6e1a47` · [字段定义](../../DATASET.md)*
