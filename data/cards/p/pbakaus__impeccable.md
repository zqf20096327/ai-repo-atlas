# pbakaus/impeccable

⭐ 121,376 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**为编码 agent 提供 UI 设计词汇与设计审查的技能包**

以技能形式安装在 Claude Code、Cursor、Codex CLI 等编码 agent 中的设计工具集，提供 24 个命令：bolder/polish 等引导命令调整界面风格，critique/audit 做 UX 评分与可访问性、性能检查；另含 62 条确定性规则的 slop 检测器（无 LLM、无 API key），可在 agent 钩子、CLI、CI（GitHub code scanning/SARIF）或 Chrome 扩展中运行。通过 npx 安装，也支持 git submodule、插件市场与手动复制。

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

- 24 个设计命令：引导（steer）、审查（critique/audit）、收尾（polish/harden）、浏览器内实时迭代
- 62 条确定性规则的 slop 检测器，无 LLM 与 API key
- 检测器可在 agent 设计钩子、CLI、CI、Chrome 扩展四种方式运行
- 兼容约 20 种编码 agent 工具，含 Claude Code/Copilot/Grok 插件安装途径

## 适用场景

- 让编码 agent 生成页面时避免千篇一律的设计默认样式
- 对已有页面/组件做 UX 评分与可访问性审计
- 在 CI 中对前端代码做设计规则检查并阻断回归

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: The design vocabulary for your coding agent. Steer with `polish` and `bolder`, review with `critique` and `audit`, a
> L13: Works with Claude Code, Cursor, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, Grok Build, OpenCode, G

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 27 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 92336 --> 124016
    line [94976, 96794, 98005, 99126, 106050, 107498, 108216, 108912, 109501, 110097, 110650, 111352, 112119, 112846, 113404, 113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376]
```

2026-10-30 94,976 → 2026-12-04 121,376（+26,400）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `72e442f0c4f5` · [字段定义](../../DATASET.md)*
