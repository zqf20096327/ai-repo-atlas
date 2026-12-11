# abryfs/agent-ste

⭐ 10 · Python · MIT · 推送 2026-10-04 · [GitHub](https://github.com/abryfs/agent-ste) · 个人维护

**让 LLM 按 ASD-STE100 受控英语写作的 Agent Skill**

以 Agent Skill 形式约束 LLM 按 ASD-STE100 简化技术英语写作，适用于人机与机机之间的说明文本。机制：对每段文字按 procedural/descriptive 分类、一词一义，交付前强制执行十轮搜索并修复（缩写、情态动词、完成时、句长超限等）。README 报告在 5 个模型家族、12 个模型上的基准测量（引用 SimpleEnglish 的基准层），并可通过 Python 脚本复现。安装经 skills CLI 或 Claude Code 插件，另有系统提示词粘贴回退。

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

- 交付前强制十轮搜索修复（情态动词、句长 20/25 词限制等）
- 基准覆盖 12 个模型、5 个家族，结果与原始数据随仓库提供
- skills CLI 检测并安装到 Claude Code/Cursor/Codex/Copilot/Gemini CLI 等
- 支持约 60/230 token 的系统提示词回退，用于无 skill 支持的工具

## 适用场景

- 让代码助手生成符合 STE 规范的技术文档
- 改进面向其他 agent 读取的工具描述与错误信息
- 复现或核验 README 中给出的基准数据

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: An Agent Skill that makes LLMs write in ASD-STE100 Simplified Technical English — the controlled language that aeros
> L10: Your agent writes long sentences, hedges with `should`, and rotates synonyms. A reader who cannot ask questions the
> L77: npx skills add abryfs/agent-ste

## 星数曲线

```mermaid
xychart-beta
    title "abryfs/agent-ste 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f8685cc158a8` · [字段定义](../../DATASET.md)*
