# zernie/testbud

⭐ 22 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/zernie/testbud) · [官网](https://testbud.dev) · 个人维护

**为 Claude Code 配置做体检的 CLI：评分并验证其规则真实生效**

testbud 是一个面向 agentic coding 配置的终端工具：读取 CLAUDE.md、skills、hooks 和 subagents 文件，给出 Integrity 与 Safety 两项 A-F 评分并列出修复项，再通过 lint/test/eval 验证每条守卫是否真的拦截问题。lint/test 默认不调用模型（test 使用脚本化模型），eval 经用户自己的 claude 或 codex CLI 运行。无服务器、无遥测，sandbox 内运行 hooks（macOS 内置、Linux 用 bubblewrap/socat），支持 CI 集成，Node 22.12+，非 JavaScript 项目可 lint 11 种 linter。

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

- audit 给出 Integrity/Safety A-F 评分并逐项给修复规则
- lint/test 不调用模型；eval 走用户自己的 claude 或 codex CLI
- hooks 在 sandbox 中运行（macOS 内置、Linux bubblewrap/socat），无可用 sandbox 时拒绝运行
- 无服务器与遥测，全部检查在本机完成

## 适用场景

- 给仓库里的 CLAUDE.md 和 skills 做质量评分并修复
- 在 CI 中拦截配置失真与数据外泄风险
- 用 eval 统计真实模型触发 skill/遵守规则的频率

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Lint your CLAUDE.md. Test your skills, subagents and hooks.
> L43: - `eval` runs a real model through your `claude` or `codex` CLI.
> L83: - **Claude Code:** everything.

## 星数曲线

```mermaid
xychart-beta
    title "zernie/testbud 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 17 --> 23
    line [18, 20, 21, 22, 22]
```

2026-12-13 18 → 2026-12-21 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `feafdc0035b5` · [字段定义](../../DATASET.md)*
