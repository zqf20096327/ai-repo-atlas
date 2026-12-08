# klarkxy/no-stop-gpt

⭐ 34 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/klarkxy/no-stop-gpt) · 个人维护 · 中文 README

**约束编码 Agent 防止过度设计的技能包**

一个面向编码类 Agent 的 Agent Skill，通过规则文档（SKILL.md、references/、agents/）约束 agent 在写代码时不引入不必要的抽象、重复状态、静默降级与冗余 UI 文案。提供四种模式：Prevent（实现时优先复用现有代码与依赖）、Audit（只读复杂度审查并给出证据支持的 keep/remove/downgrade/decide 结论）、Sweep（限定范围的简化与遗留清理）、Less is more（精简界面文案）。通过 skills CLI 或整目录复制安装，附 lint 脚本校验技能格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种模式：Prevent/Audit/Sweep/Less is more，各有对应的调用示例
- Audit 模式为只读审查，输出带证据的 keep/remove/downgrade/decide 结论
- 支持 npx skills CLI 安装或手动复制 skills/no-stop-gpt/ 目录
- 附带 python3 scripts/lint_skill.py 校验脚本

## 适用场景

- 实现新功能时强制 agent 优先复用现有代码与依赖
- 对 diff 做只读的过度设计审查
- 清理子系统中的死代码与遗留路径
- 精简前端界面上的冗余文案

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: An agent skill that keeps coding agents from adding unnecessary abstractions, duplicate state, silent fallbacks, an
> L31: Invoke `no-stop-gpt` explicitly or let a compatible agent auto-discover it:

## 星数曲线

```mermaid
xychart-beta
    title "klarkxy/no-stop-gpt 星数(近 10 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-05", "2026-12-08"]
    y-axis "stars" 24 --> 35
    line [25, 27, 28, 29, 30, 31, 32, 33, 34, 34]
```

2026-11-08 25 → 2026-12-08 34（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0618c0b54ba7` · [字段定义](../../DATASET.md)*
