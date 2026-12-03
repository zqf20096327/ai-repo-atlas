# microsoft/SkillOpt

⭐ 19,509 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/microsoft/SkillOpt) · [官网](https://aka.ms/skillopt) · 组织维护 · 中文 README

**为冻结 LLM agent 训练可复用自然语言技能的文本优化器**

SkillOpt 将 agent 的技能文档视为可训练状态，在不改动模型权重的前提下，用独立的优化器模型把带评分的 rollout 转化为对单一技能文档的受限增删改编辑；默认路径中候选编辑仅在提升 held-out 验证分数时被接受，配合文本学习率预算、拒绝编辑缓冲与逐 epoch 慢/元更新。部署产物为约 300–2,000 token 的 best_skill.md，推理期零额外模型调用。含训练循环、多后端、六个内置基准与 WebUI 面板，面向构建与评测 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 11.6 天,年发版 2,68 位贡献者
- 涨星:近 1 天 **+39**(自 20261016 起算)
- 安装:pypi 包 `skillopt` 月下载 12,972
- 平台:WINDOWS / WEB · 协议:MCP

## 能力要点

- 以验证门控的文本编辑训练技能文档，部署零推理期模型调用
- 产物 best_skill.md 可跨模型规模、跨 harness、跨相邻基准迁移
- 多后端支持 OpenAI/Azure/Claude/Qwen/MiniMax 及 OpenAI 兼容协议
- 提供 WebUI 监控面板与 skillopt-sleep 离线自进化 CLI

## 适用场景

- 为固定的 LLM agent 迭代优化系统提示/技能文档
- 在 Codex CLI 或 Claude Code 等 harness 上提升任务成功率
- 搭建自定义基准与后端做技能训练实验

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: > 🧭 **SkillOpt is part of the AgentOpt series**, which optimizes each part of an agent system: **SkillOpt** · EnvOpt
> L23: - **[2026-06-02]** 🎉 **SkillOpt v0.1.0 is now available on PyPI!** Install with `pip install skillopt`. This initia
> L101: SkillOpt is part of the **AgentOpt** series from Microsoft Research. Each project treats one part of an agent syst

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SkillOpt 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 18573 --> 19594
    line [18767, 18783, 18787, 18801, 18658, 18945, 19002, 19038, 19067, 19078, 19088, 19108, 19123, 19150, 19163, 19169, 19179, 19180, 19193, 19262, 19300, 19321, 19338, 19407, 19457, 19509]
```

2026-10-30 18,767 → 2026-12-03 19,509（+742）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `8a28599100b2` · [字段定义](../../DATASET.md)*
