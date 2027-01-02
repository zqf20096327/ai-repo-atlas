# Bl0ck154/unhobbling-agent-harnesses

⭐ 10 · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Bl0ck154/unhobbling-agent-harnesses) · 个人维护

**面向任意 LLM 的 Agent 提示与编排审计技能包**

对 Anthropic Claude Code 的 prompt-audit 与 harness-audit 技能做的 provider 无关改编，以单个 Agent Skills 技能形式提供，含两种审计模式：prompt audit 检查系统提示、AGENTS.md/CLAUDE.md、技能与工具描述中的过时、冲突、冗余指令；harness audit 检查执行循环、路由、重试、上下文与资源限制等编排结构。每条发现给出文件、目标模型/路由、证据、建议动作、风险与验证步骤。技能本身无运行时、SDK、API key 依赖，在具备项目访问能力的编码 Agent 中调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- prompt audit：检查系统提示、技能、工具描述与请求构造中的过时与冲突指令
- harness audit：检查执行循环、路由、子 Agent、重试、上下文与缓存等编排问题
- 每条发现含文件定位、目标模型/路由、证据、建议、风险与验证步骤
- 支持安装到 claude-code/codex/antigravity-cli 等客户端，或直接读取 SKILL.md

## 适用场景

- 用编码 Agent 审计本仓库中 Agent 提示与编排的实际生产模型与回退路由
- 在更换底层模型前清理为旧模型调优的冗余结构与工作流
- 在保留授权、幂等等硬保障的前提下移除多余的质量检查以降低 token 开销

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: A provider-neutral adaptation of Anthropic's **prompt-audit** and **harness-audit** skills from Claude Code. Audit A
> L18: One Agent Skills skill, two audit modes. No runtime, SDK, API key or additional service is required by the skill it
> L44: Choose **prompt audit** for system prompts, AGENTS.md, CLAUDE.md, skills, tool descriptions and request constructio

## 星数曲线

```mermaid
xychart-beta
    title "Bl0ck154/unhobbling-agent-harnesses 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 7, 9, 10, 10]
```

2026-12-16 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `39060c5b21a6` · [字段定义](../../DATASET.md)*
