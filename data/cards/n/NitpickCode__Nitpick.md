# NitpickCode/Nitpick

⭐ 76 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/NitpickCode/Nitpick) · [官网](https://nitpickcode.github.io/nitpick-website/) · 个人维护

**面向开发者的 AI PR 代码审查工具，只报真实 bug 与安全问题**

Nitpick 以 GitHub Action 或 CLI 形式读取 pull request diff，标记真实 bug 与安全问题，不对风格、命名、格式发表意见。机制包括：每次审查输出 0-100 sure-o-meter 分数（基于模型置信度、风险与变更规模）、敏感路径强制高风险、意图核验、diff 超 60,000 字符截断且不批准、把 diff 中的注入指令文本报告为高危发现。审批为建议性，不替代人工审批。通过 OpenAI 兼容端点接入多个 provider，支持本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每 PR 一条粘性评论列出问题与修复建议并随 push 更新
- sure-o-meter 评分机制，低于 80 分或高风险触发人工审查
- 将 diff 视为不可信数据，注入指令文本报为高危发现
- CLI 退出码区分干净/发现问题/审查失败，可接入 pre-push hook

## 适用场景

- 在 GitHub CI 中自动审查团队 pull request
- 审查外部贡献者的 fork PR
- 本地提交前用 CLI 审查未提交改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Free, open-source AI code review for pull requests. Nitpick reads the diff and flags
> L13: Use it as a GitHub Action or from the command line.
> L157: |`ai-base-url`|`https://generativelanguage.googleapis.com/v1beta/openai`|Any OpenAI-compatible endpoint.|

## 星数曲线

```mermaid
xychart-beta
    title "NitpickCode/Nitpick 星数(近 12 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 37 --> 79
    line [40, 45, 49, 51, 56, 57, 59, 61, 60, 61, 67, 76]
```

2026-12-18 40 → 2027-01-01 76（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d854590bd620` · [字段定义](../../DATASET.md)*
