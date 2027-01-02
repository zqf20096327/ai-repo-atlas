# zernie/testbud

⭐ 23 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/zernie/testbud) · [官网](https://testbud.dev) · 个人维护

**Claude Code 配置的 linter 与测试工具：校验 CLAUDE.md、skills、hooks**

针对 Claude Code 配置的检查工具，提供四条命令：audit 在本机读取文件并按 Integrity/Safety 给出 A-F 评级与修复建议；lint 在 CI 中校验 CLAUDE.md 标记的文件、脚本与 linter 规则真实存在；test 在沙箱中用脚本化模型运行 hooks；eval 通过用户的 claude CLI 运行真实模型衡量规则遵循率。默认不调用模型，需 Node 22.12+，通过 npm/npx 分发，无服务端、不上传数据。Codex 支持进行中。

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

- audit/lint/test 三条路径不调用模型，eval 经用户 claude CLI 按需调用
- hooks 在 macOS 内置或 Linux bubblewrap/socat 沙箱中运行
- lint 覆盖 11 种 linter，跨 Python/Rust/Go/Kotlin/Java/Ruby/CSS
- 无服务端：无上传、无账号、无遥测

## 适用场景

- CI 中校验 CLAUDE.md 引用的脚本与规则未被悄悄移除
- 测试 Claude Code hooks 是否按预期运行
- 用 eval 衡量 agent 实际遵循自定义规则的比例
- 审计公开 Claude Code 插件中的工具与 skills 配置错误

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Tests for your Claude Code setup: check CLAUDE.md references, test skills, subagents and hooks.
> L6:  Like ESLint and Jest, for your Claude Code setup. Codex support is in progress.
> L56: |Command|What it checks|Where|Model?|

## 星数曲线

```mermaid
xychart-beta
    title "zernie/testbud 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 17 --> 24
    line [18, 20, 21, 22, 23, 23]
```

2026-12-13 18 → 2027-01-02 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `202fba63cd1b` · [字段定义](../../DATASET.md)*
