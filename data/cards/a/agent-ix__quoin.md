# agent-ix/quoin

⭐ 20 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/agent-ix/quoin) · 组织维护

**给编码代理用的规范驱动开发技能包：先写规格再实现**

Quoin 是面向 Claude Code、Codex 等 coding agent 的技能与工作流插件包，提供 /specify、/spec-review、/spec-to-plan、/gap-analysis 等命令，按 ISO/IEC/IEEE 29148 编写并校验软件规格，再做规划、实现与差距审计；基于自家的 Quire 文档标准与验证引擎，以 Markdown 直接产出可追溯规格。安装分两步：npm 安装 CLI，再向各 agent 添加插件；无需 Anthropic API key，使用现有 agent 订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 specify/spec-review/spec-to-plan/gap-analysis 等一组 agent 技能
- 规格遵循 ISO/IEC/IEEE 29148，由 Quire 引擎校验
- 同一技能包可安装到 Claude Code、OpenAI Codex、opencode、GitHub Copilot
- 测试矩阵由验收标准与测试 trace 标签自动计算

## 适用场景

- 让编码代理先产出校验过的需求规格再写代码
- 对已有代码库做需求覆盖与测试证据的差距审计
- 把 StR/FR/NFR 转成 TDD 项目计划并跟踪任务完成

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: `quoin` is a bundle of **Quire modules**, **agent skills**, and **workflows** for
> L136: Installing quoin is **two steps**: the native CLI (via npm, or from a GitHub Release) and a
> L138: into **Claude Code, OpenAI Codex, opencode, and GitHub Copilot** — pick your agent below. No

## 星数曲线

```mermaid
xychart-beta
    title "agent-ix/quoin 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-22 20 → 2026-12-21 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ae034b59a2be` · [字段定义](../../DATASET.md)*
