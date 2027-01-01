# FlorianBruniaux/flow-lean

⭐ 29 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/FlorianBruniaux/flow-lean) · 个人维护

**给 LLM agent 输出瘦身的行为控制技能包：简洁、行动优先、保留证据与风险**

以 Markdown 技能形式装入 Claude Code、Codex 等宿主的输出控制规则集，融合 ponytail（最小方案）、i-have-adhd（行动优先）、caveman（零废话密度）三个技能为一条规则。提供 /flow-lean detailed|concise|ultra 三档密度切换、recap 控制、D1/R1 稳定引用柄、可选 Skills used 页脚，并按风险保留条件与授权边界。Claude Code 与 Codex 有插件市场原生安装路径，其余宿主可直接加载 SKILL.md；含 25 例回归评测与 API 评测工具。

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

## 能力要点

- 三档密度切换 /flow-lean detailed|concise|ultra（lite/full 别名）
- 模型无关的纯 Markdown 规则，其他宿主可加载同一 SKILL.md
- 融合 caveman/ponytail/i-have-adhd 三个技能为单一规则
- 附 25 例回归评测套件与 API 驱动的盲评 harness

## 适用场景

- 让编码 agent 回答直接给出命令与结论而不是冗长铺垫
- 压缩 LLM 输出篇幅同时保留风险提示与可验证证据
- 在多个宿主（Claude Code/Codex/其他）间使用同一套输出规范

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: Adaptive output control for LLM agents: minimal solution, action-first
> L10: Claude Code and Codex; other hosts can load the same plain-Markdown skill.
> L106: Use the canonical `skills/flow-lean/SKILL.md`

## 星数曲线

```mermaid
xychart-beta
    title "FlorianBruniaux/flow-lean 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-31", "2027-01-01"]
    y-axis "stars" 23 --> 30
    line [24, 27, 29, 29]
```

2026-12-03 24 → 2027-01-01 29（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `ee5532aec397` · [字段定义](../../DATASET.md)*
