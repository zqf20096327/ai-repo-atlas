# microsoft/SkillOpt

⭐ 20,300 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/SkillOpt) · [官网](https://aka.ms/skillopt) · 组织维护 · 中文 README

**为冻结 LLM agent 训练可复用自然语言技能的文本空间优化器**

SkillOpt 将技能文档视为冻结 agent 的可训练状态，用独立的优化器模型把打分 rollout 转换为对单个技能文档的有界增删改编辑；默认路径要求候选编辑严格提升 held-out 验证分数才被接受，并配有文本学习率预算、被拒编辑缓冲与按 epoch 的慢/元更新。部署产物为 300–2,000 token 的 best_skill.md，在推理期不增加模型调用。支持 OpenAI/Azure/Claude/Qwen/MiniMax 后端、六个内置基准与可选 WebUI 监控面板，v0.2.0 附带 nightly 离线自我演化引擎 skillopt-sleep。安装方式为 pip（Python 3.10+）。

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

- 以 rollout→reflect→aggregate→select→update→evaluate 的训练循环优化技能文档
- 验证门控更新：候选编辑需严格提升 held-out 验证分数
- 多后端支持（OpenAI/Azure/Claude/Qwen/MiniMax）与 openai_compatible 兼容协议
- 部署产物 best_skill.md 在推理期零额外模型调用

## 适用场景

- 为编码 agent（Claude Code/Codex CLI）训练可复用的任务技能文档
- 在不改动模型权重的前提下按基准迭代优化 agent 表现
- 通过 nightly 离线引擎复盘历史会话并沉淀已验证技能

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L24: - **[2026-06-02]** 🎉 **SkillOpt v0.1.0 is now available on PyPI!** Install with `pip install skillopt`. This initia
> L33: **SkillOpt treats the skill document as the trainable state of a frozen
> L102: SkillOpt is part of the **AgentOpt** series from Microsoft Research. Each project tackles one part of an agent sys

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SkillOpt 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 19200 --> 20400
    line [19300, 19321, 19338, 19407, 19457, 19509, 19545, 19575, 19598, 19672, 19741, 19818, 19845, 19863, 19877, 19904, 19961, 19991, 20042, 20063, 20088, 20120, 20203, 20240, 20262, 20281, 20300]
```

2026-11-27 19,300 → 2026-12-26 20,300（+1,000）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5ae3a71c730c` · [字段定义](../../DATASET.md)*
