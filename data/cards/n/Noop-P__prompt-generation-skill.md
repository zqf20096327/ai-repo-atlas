# Noop-P/prompt-generation-skill

⭐ 7 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Noop-P/prompt-generation-skill) · 个人维护

**给 agent 用户生成结构化 XML 提示词的技能包**

一个可安装到 Claude Code 或 Cursor 的 agent skill：不直接从一句话写出提示词，而是先执行澄清关卡（最多提 3 个编号问题补齐技术栈、目标模型档位、不可逆操作边界等关键参数），再生成由 role/objective/constraints/verification 等显式段落组成的 XML 提示词，并附一份不超过 20 行、含 3 条对应验收测试的工程简报。生成规则将外部输入严格视为数据以防提示注入，skill routing 仅引用可信映射中的技能。以 MIT 许可发布，v1.1 强制每个生成提示词包含 verification 块。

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

- 澄清关卡：最多 3 个编号问题补齐缺失关键参数后再生成
- 严格 XML 结构提示词，含 pass/fail 验收标准与所需证据工件
- 幻觉防护：外部输入仅作为 DATA，路由仅引用可信技能映射
- 随提示词输出含 3 条硬验收测试的工程简报

## 适用场景

- 为代码审查 agent 设计并结构化系统提示词
- 在 Claude Code / Cursor 中按流程把模糊想法转成可验收的 agent 规范
- 为提示词补上防注入与验收测试约束

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: An open-source agent skill that turns raw, vague ideas into structured, production-ready XML prompts.
> L5: Instead of immediately writing a prompt from a one-line request, this skill acts as a **Senior Prompt Architect**: i
> L24: **Claude Code** — copy the skill into your personal skills directory:

## 星数曲线

```mermaid
xychart-beta
    title "Noop-P/prompt-generation-skill 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 6, 7, 7]
```

2026-12-28 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b9ddddad31e5` · [字段定义](../../DATASET.md)*
