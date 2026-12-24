# NitpickCode/Nitpick

⭐ 59 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/NitpickCode/Nitpick) · [官网](https://nitpickcode.github.io/nitpick-website/) · 组织维护

**开源 AI 代码审查工具：审查 PR 中的真实 bug 与安全问题**

Nitpick 读取 pull request 的 diff，标记真实 bug 与安全问题，不评论风格、命名或格式。以 GitHub Action 或 CLI（nitpick-cli）形式提供。机制上为每次审查生成 0-100 的 sure-o-meter 分数（综合模型置信度、风险、变更规模），仅当无发现、意图匹配既定目标、分数≥80 且无需人工审查时才批准；diff 超过 60,000 字符被截断且永不批准；把 diff 内容当不可信数据，其中的提示注入文本会被报告为高严重度发现。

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

- 通过 GitHub Action 在 PR 上发布审查评论并运行检查
- sure-o-meter 评分机制决定批准或请求人工审查
- 支持 OpenAI 兼容端点（Gemini、Groq、OpenRouter、Ollama）
- CLI 可接入 pre-push hook，发现问题时以退出码 1 退出

## 适用场景

- 在 CI 中自动审查 pull request 的 bug 与安全问题
- 对分支相对 main 的未提交改动做提交前审查
- 接入 pre-push hook 在推送前检查代码

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Free, open-source AI code review for pull requests. Nitpick reads the diff and flags
> L13: Use it as a GitHub Action or from the command line.
> L151: |`ai-base-url`|`https://generativelanguage.googleapis.com/v1beta/openai`|Any OpenAI-compatible endpoint.|

## 星数曲线

```mermaid
xychart-beta
    title "NitpickCode/Nitpick 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39 --> 60
    line [40, 45, 49, 51, 56, 57, 59]
```

2026-12-18 40 → 2026-12-24 59（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `52bfed1fc786` · [字段定义](../../DATASET.md)*
