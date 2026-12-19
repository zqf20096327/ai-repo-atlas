# NitpickCode/Nitpick

⭐ 49 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/NitpickCode/Nitpick) · 个人维护

**开源 AI 代码审查工具：只报真实 bug 与安全问题的 PR 审查**

以 GitHub Action 与 CLI 两种形式运行的 AI 代码审查工具：读取 pull request diff，只标记真实 bug 与安全问题，不对风格、命名、格式发表评论。每次 PR 发一条汇总评论并随推送更新；发现问题则检查失败，无问题则批准。内置 fail-closed 机制（模型回复不可解析、diff 超 60,000 字符均不视为批准），并将 diff 中试图指示模型的文本作为高危发现上报。依赖外部 AI provider 的 API key，默认 Gemini。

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

- GitHub Action 与 CLI（npx nitpick-cli）两种使用方式
- 仅报真实 bug 与安全问题，不评论风格与格式
- fail-closed：异常模型回复或超限 diff 一律不批准
- diff 中的提示注入文本被报告为高危发现

## 适用场景

- 在 CI 中对每个 pull request 自动做 bug 与安全审查
- 用 CLI 在 pre-push hook 中审查未提交或分支变更
- 用自有 GitHub App 身份发布并批准审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Free, open-source AI code review for pull requests. Nitpick reads the diff and flags
> L13: Use it as a GitHub Action or from the command line.

## 星数曲线

```mermaid
xychart-beta
    title "NitpickCode/Nitpick 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 39 --> 46
    line [40, 45]
```

2026-12-18 40 → 2026-12-19 45（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb8f85c89675` · [字段定义](../../DATASET.md)*
