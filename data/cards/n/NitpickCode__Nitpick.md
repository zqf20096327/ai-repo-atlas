# NitpickCode/Nitpick

⭐ 76 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/NitpickCode/Nitpick) · [官网](https://nitpickcode.github.io/nitpick-website/) · 组织维护

**开源 AI 代码审查工具：只报真实 bug 与安全问题的 PR 评审**

Nitpick 读取 PR diff，用 LLM 指出真实 bug 与安全问题，不评论风格、命名或格式。可作为 GitHub Action 或 CLI（npx nitpick-cli）运行，每次 PR 维护一条可更新的状态评论，并输出基于模型置信度、风险与变更规模的 sure-o-meter 分数；高风险路径、大变更、低分或存在发现时请求人工评审，仅在无发现且意图可验证时批准。通过 OpenAI 兼容端点接入任意 provider，默认 Gemini。批准为建议性质，不替代必需的人工审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub Action 与 CLI 双形态，CLI 退出码可嵌入 pre-push hook
- sure-o-meter 评分机制：风险、规模、模型置信度综合，低于 80 请求人工评审
- 将 diff 视为不可信输入，提示注入文本会作为高严重度发现上报
- 支持任意 OpenAI 兼容端点，含 Ollama 本地模型

## 适用场景

- 在 CI 中自动评审 pull request 并拦截含 bug/安全问题的变更
- 用本地 Ollama 模型做离线代码审查
- fork 贡献评审场景中避免暴露 secrets 的 diff 审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Free, open-source AI code review for pull requests. Nitpick reads the diff and flags
> L13: Use it as a GitHub Action or from the command line.
> L161: |`ai-api-key`|none, required|API key for the AI provider.|

## 星数曲线

```mermaid
xychart-beta
    title "NitpickCode/Nitpick 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 79
    line [40, 45, 49, 51, 56, 57, 59, 61, 60, 61, 67, 76, 76]
```

2026-12-18 40 → 2027-01-02 76（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `3b912e8cf375` · [字段定义](../../DATASET.md)*
