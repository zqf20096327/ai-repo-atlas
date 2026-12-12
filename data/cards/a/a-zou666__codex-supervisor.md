# a-zou666/codex-supervisor

⭐ 3 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/a-zou666/codex-supervisor) · 个人维护 · 中文 README

**约束 Codex/GPT 编码子智能体行为的督工规则与门禁脚本**

提供一套面向 Codex/GPT 等编码子智能体的规则文件与自动质检脚本，针对保守降格、暗藏 try-catch、多余跑测、越界改文件等行为。方式 A 由主 AI 读取 SKILL.md 派活并用 Node 门禁脚本 verify-codex-turn.mjs 硬质检，包含 Mode A/B 分流、阶段锁、测试预算锁与打回返工闭环；方式 B 仅将规则追加到 ~/.codex/AGENTS.md。附 4 组实验指标表与 8 模型隔离盲评结果，脚本零外部依赖并带 GitHub Actions CI。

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

- verify-codex-turn.mjs 门禁脚本：检查越界文件、forbid-pattern、执行测试并输出 PASS/REWORK
- 多工具通道映射表覆盖 Antigravity、Codex CLI、Claude Code/Cursor/MCP 的调用方式
- SKILL.md + 全局规则片段，支持安装到用户级全局 Skills 目录
- 脚本零外部依赖，自带 7 组单元自测与 Node 20/22 CI

## 适用场景

- 在主 AI 中派活给 Codex 修 Bug/重构时严控改动边界
- 只用 Codex CLI 独立做新项目时追加工作规范
- 用门禁脚本对智能体产出做只读安全审计

## 场景标签

`编码 Agent` `提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一套专门治 Codex / GPT **保守降格、暗藏 try-catch、跑测拖沓、顺手乱改文件**的督工规则与自动质检脚本。
> L78: ### 客观门禁脚本（`verify-codex-turn.mjs`）
> L91: |抽象动作|Antigravity (`agy-powertools_external`)|OpenAI Codex CLI|Claude Code / Cursor / MCP|

## 星数曲线

```mermaid
xychart-beta
    title "a-zou666/codex-supervisor 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f82e39c2fd35` · [字段定义](../../DATASET.md)*
