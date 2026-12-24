# elementsinteractive/lgtm-ai

⭐ 26 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/elementsinteractive/lgtm-ai) · [官网](https://www.elements.nl) · 组织维护

**AI 代码审查 CLI：为 GitHub/GitLab PR 生成审查与审查指南**

以 Python 包与 Docker 镜像分发的命令行工具，读取 pull request 后交给多个 AI agent 生成代码审查或审查者指南，可经 --publish 以评论形式发布回 PR 页面。审查输出带五级评分（LGTM 至 Abandon）与正确性、质量、测试、安全四类内联评论及三级严重度。模型完全可配置，支持 OpenAI、Gemini、Claude、Mistral、DeepSeek 及任意 OpenAI 兼容本地模型；提供 MCP server 形态，可接入 Claude Desktop、VS Code 等，并附 CI/CD 集成示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 PR 并经多个 AI agent 生成审查，含五级评分与四类评论/三级严重度
- 支持 OpenAI、Gemini、Claude、Mistral、DeepSeek 及 OpenAI 兼容的本地自定义模型（--model-url）
- 可关联 GitHub/GitLab/JIRA issue 或 user story 作为审查上下文
- 提供 MCP server 模式与 GitHub Action / GitLab CI 集成

## 适用场景

- 在 GitLab/GitLab CI 流水线里对合并请求自动生成代码审查
- 为人类审查者生成带上下文的审查指南
- 本地改动在不开 PR 的情况下与 main 分支对比获得 AI 审查
- 通过 MCP 在 Claude Desktop/VS Code 中调用代码审查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L13: lgtm-ai is your AI-powered code review companion. It generates code reviews using your favorite LLMs and helps huma
> L96: lgtm reads the given pull request and feeds it to several AI agents to generate a code review or a reviewer guide. 
> L176: |Provider|Example Models|API Key Setup|

## 星数曲线

```mermaid
xychart-beta
    title "elementsinteractive/lgtm-ai 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ae386a3a5da0` · [字段定义](../../DATASET.md)*
