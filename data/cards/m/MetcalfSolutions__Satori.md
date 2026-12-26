# MetcalfSolutions/Satori

⭐ 137 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/MetcalfSolutions/Satori) · [官网](https://metcalf.solutions/satori/) · 个人维护

**给 AI agent 装上的心理哲学反思对话技能，供开发者与终端用户使用**

Satori 是一个 SKILL.md 形式的开源 AI 技能（v6.8.0，Apache 2.0），在 Claude Code、Cursor、Gemini CLI、Codex 等 CLI/IDE 环境及网页聊天中作为心理/哲学陪伴角色运行。整合 18 个哲学与冥想传统、6 步反思模型、9 条行为准则，本地 SQLite 记忆库（~/.satori/memory/）保存用户记忆且无云端遥测。内置三级风险门控区分危机与存在性困扰；通过 350 案例基准验证触发与安全边界。明确声明不替代治疗、不做诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 18 个哲学与冥想传统的反思对话技能，每轮最多一个视角加一个开放问题
- 本地 SQLite 记忆库（0700/0600 权限），零云端遥测
- 三级风险门控区分急性危机与存在性困扰，附 9 个地区转介
- 350 案例触发基准：纯代码提示 98.0% 不激活率

## 适用场景

- 在代码编辑器里聊工作倦怠而不干扰编码工作流
- 深夜存在性困扰时希望 AI 不堆砌安慰话术
- 在本地模型（Ollama/LM Studio）上私下使用反思对话

## 场景标签

`AI 助手` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13:  Psychologically Grounded Wisdom Companion for Inner Life
> L14:  18 Philosophical &amp; Contemplative Traditions · 6-Step Reflective Model · 9 Immovables · Local SQLite Memory Vau
> L19: npx skills add metcalfsolutions/satori

## 星数曲线

```mermaid
xychart-beta
    title "MetcalfSolutions/Satori 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 124 --> 138
    line [125, 126, 127, 128, 129, 130, 131, 132, 133, 135, 136, 137, 137]
```

2026-11-27 125 → 2026-12-26 137（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0af5f8ba3441` · [字段定义](../../DATASET.md)*
