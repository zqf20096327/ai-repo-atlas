# NitpickCode/Nitpick

⭐ 51 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/NitpickCode/Nitpick) · [官网](https://nitpickcode.github.io/nitpick-website/) · 个人维护

**AI PR 审查工具：读取 diff 只报真实 bug 与安全问题**

Nitpick 是面向 pull request 的 AI 代码审查工具，读取 diff 后仅标记真实 bug 与安全问题，不评论风格、命名或格式。以 GitHub Action 与 CLI（npx nitpick-cli）两种形态提供；审查以每 PR 一条评论呈现并随 push 更新，发现问题则使检查失败，无问题则批准，并支持 GitHub App 机器人身份发布。依赖外部 AI 提供商 API key，通过 OpenAI 兼容端点接入 Gemini/Groq/OpenRouter/Ollama；diff 超 60,000 字符截断且截断时永不批准，模型调用超时 120 秒。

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

- GitHub Action 与 CLI 两种运行方式
- 兼容 OpenAI 端点，支持 Gemini/Groq/OpenRouter/Ollama 提供商
- diff 超 60,000 字符截断且截断时永不批准（fail closed）
- 将 PR 内文本视为不可信数据，提示注入报告为高严重级发现

## 适用场景

- 在 GitHub PR 上自动审查并附带修复建议
- 用 CLI 在 pre-push 钩子里检查未提交改动
- 配合 fork 贡献流程用 pull_request_target 审查外部提交

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Free, open-source AI code review for pull requests. Nitpick reads the diff and flags
> L98: |`ai-base-url`|`https://generativelanguage.googleapis.com/v1beta/openai`|Any OpenAI-compatible endpoint.|

## 星数曲线

```mermaid
xychart-beta
    title "NitpickCode/Nitpick 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 39 --> 52
    line [40, 45, 49, 51]
```

2026-12-18 40 → 2026-12-21 51（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a22c58200b13` · [字段定义](../../DATASET.md)*
