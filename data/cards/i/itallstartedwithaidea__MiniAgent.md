# itallstartedwithaidea/MiniAgent

⭐ 14 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/itallstartedwithaidea/MiniAgent) · [官网](https://itallstartedwithaidea.com/work/advertising-hub/) · 个人维护 · 中文 README

**可从零训练的广告领域小模型，附 14 平台 MCP 模板与 agent 技能**

一个仓库包含三部分：基于 minimind fork 从零或微调训练的广告领域小型语言模型（26M-104M 参数，可在单 GPU 约 2 小时完成训练，作者声明 v0.1 概念验证阶段输出连贯性有限）；14 个广告平台的 MCP server 模板（多数工具为占位符，尚未接入真实平台）；以及兼容 Claude Code/Codex/Gemini CLI 的 SKILL.md 格式技能集。提供预训练权重下载、训练数据集、广告领域评测基准与一键安装脚本。面向付费媒体从业者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 26M-104M 参数广告领域模型，单 GPU 约 2 小时可从零训练
- 14 个广告平台 MCP server 模板（作者声明多为占位符）
- 5 个 SKILL.md 技能：账户审计、PPC 计算、安全写入（CEP 协议）
- 自带 Ad-Bench、GAQL-Eval 等广告领域评测基准

## 适用场景

- 训练一个懂 GAQL 和 PPC 术语的自有领域小模型
- 为 Claude Code / Cursor 等配置广告分析类 MCP 工具与技能
- 用自带基准评测模型对广告知识的掌握程度

## 场景标签

`模型训练` `微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L24: 1. **A trainable advertising AI** — Fork of minimind (Apache 2.0, 42k stars) retrained on advertising domain data. 
> L28: 3. **An agent skills platform** — Claude Code skills, Codex skills, Gemini CLI skills for advertising analysis, aud
> L59: > **Current quality**: The model has absorbed advertising vocabulary and concepts (CPA, ROAS, GAQL, impression shar

## 星数曲线

```mermaid
xychart-beta
    title "itallstartedwithaidea/MiniAgent 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a3d3ea62419d` · [字段定义](../../DATASET.md)*
