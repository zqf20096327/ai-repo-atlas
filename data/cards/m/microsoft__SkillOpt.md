# microsoft/SkillOpt

⭐ 19,672 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/microsoft/SkillOpt) · [官网](https://aka.ms/skillopt) · 组织维护

**为冻结 LLM agent 训练可复用自然语言技能的文本空间优化器**

SkillOpt 将技能文档视作冻结 agent 的可训练状态，用优化器模型把带评分的 rollout 转成对单个技能文档的受限增删改编辑，默认路径要求候选编辑在留出验证集上严格提升才被接受，另含文本学习率预算、被拒编辑缓冲与逐 epoch 慢/元更新。部署产物为 300–2,000 token 的 best_skill.md，推理阶段零额外模型调用。提供 PyPI 包、WebUI 监控面板、六个内置基准与多后端支持，附 SkillOpt-Sleep 离线自我演化 CLI。属微软 AgentOpt 系列项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 11.6 天,年发版 2,68 位贡献者
- 涨星:近 1 天 **+39**(自 20261016 起算)
- 安装:pypi 包 `skillopt` 月下载 12,972
- 平台:WINDOWS / WEB · 协议:MCP

## 能力要点

- 以验证门控的轨迹驱动编辑训练技能文档，不改模型权重
- 部署产物为 300–2,000 token 的 best_skill.md，推理时零额外模型调用
- 多后端支持：OpenAI/Azure/Claude/Qwen/MiniMax，含 openai_compatible 通用后端
- 提供 WebUI 监控面板与 skillopt-sleep 离线自我演化 CLI

## 适用场景

- 为冻结的 LLM agent 系统训练可复用技能文档
- 在多个基准上对 agent 技能做系统化训练与评测
- 对本地编码 agent 的历史会话做离线技能沉淀与整合

## 场景标签

`模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L32: **SkillOpt treats the skill document as the trainable state of a frozen
> L63: A backend = a chat / exec target (e.g. `openai_chat`, `claude_chat`,
> L101: SkillOpt is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent sys

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SkillOpt 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 18557 --> 19773
    line [18658, 18945, 19002, 19038, 19067, 19078, 19088, 19108, 19123, 19150, 19163, 19169, 19179, 19180, 19193, 19262, 19300, 19321, 19338, 19407, 19457, 19509, 19545, 19575, 19598, 19672, 19672]
```

2026-11-07 18,658 → 2026-12-08 19,672（+1,014）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ee3c0dac7ce4` · [字段定义](../../DATASET.md)*
