# Johna2an/critical-thinking

⭐ 11 · HTML · MIT · 推送 2026-06-13 · [GitHub](https://github.com/Johna2an/critical-thinking) · 个人维护

**让 Claude 以显式概率与可证伪论证进行推理的 Agent Skill**

面向 Claude Code 与其他支持 Agent Skills 格式的 agent 栈的技能包，由一个 SKILL.md 操作手册、9 个参考库和 51 个书籍教学文件（均为 markdown）组成，无需构建、依赖或 API key。加载后 Claude 会给出校准概率、先锚定基准率、为每个结论附带证伪条件并运行 premortem。仓库附完整评测框架、五轮盲评转录与判分文件，第 5 轮对 19 个条件（含 14 个竞品技能与免费提示技术）计价。使用中载入约 14k token 上下文，作者注明其为成本最高的条件之一。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md + 9 参考库 + 51 书籍文件的三层渐进披露结构
- 8 个推理阶段、18 条 NEVER 失败模式清单与 10 条指令冲突裁定规则
- 附完整盲评框架、全部转录与判分 JSON，19 条件按 token 计价
- 自触发于推理类请求，任何支持 SKILL.md 格式的 agent 栈均可加载

## 适用场景

- 让 Claude Code 在判断类问题上给出显式概率与证伪条件
- 对结论做红队式自查与 premortem
- 参考其评测方法对自家 agent 技能做盲评与成本遥测

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A Claude Code skill distilled from 51 books on judgment, blind-evaled against GPT-5.5, with the full eval harness 
> L17: **critical-thinking** is an open-source Agent Skill for Claude Code and Claude-based agents that makes Claude reaso
> L25: |What|An Agent Skill: one operating manual (SKILL.md) + 9 reference libraries + 51 book teaching files, all markdow

## 星数曲线

```mermaid
xychart-beta
    title "Johna2an/critical-thinking 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-26 10 → 2026-12-30 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a7e13b6ba544` · [字段定义](../../DATASET.md)*
