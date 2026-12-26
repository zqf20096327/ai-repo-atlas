# dharmeshgurnani/codeotter

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/dharmeshgurnani/codeotter) · [官网](https://codeotter.io) · 个人维护 · 中文 README

**自托管 AI 代码审查工具：对 PR 生成评分与合并门禁**

自托管的 AI 拉取请求审查工具：通过 CLI、Web 面板、GitHub Action 与 MCP 服务器对 diff 生成审查意见、6 项 0-100 评分和 9 项合并门禁，可按 AGENTS.md/CLAUDE.md 团队规范执行并内联提交修复。支持 GitHub、GitLab、Gitea、Forgejo 等 git 平台；可用 Anthropic/OpenAI 等托管 API key，也可经 Ollama 或本地 GGUF 端点运行开源模型实现离线审查。npm 提供 CLI/TUI/MCP，Web 应用经 Docker 或源码运行，AGPL-3.0 许可，声明零遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 项 0-100 评分与 9 项合并门禁，由 System 1 模型单次通过产出
- 支持本地开源模型（Ollama、GGUF）与多种托管 API 提供商混搭
- 提供 CLI、终端 UI、MCP 服务器与 GitHub Action（standalone/server 两种）
- 一键从 Hugging Face 下载 GGUF 与 CodeT5 模型，识别 GPU

## 适用场景

- 在 CI 中对每个 PR 自动留评分卡评论并按门禁拦截
- 内网/离线环境下用本地模型做代码审查
- 通过 Claude Code、Cursor 等 MCP 客户端调用审查工具
- 接入 GitHub/Gitea/Forgejo 等多种 git 平台的 PR 流程

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: ### AI pull request review that runs on a local model. No API key, no per-seat bill.
> L160: A System 1 model answers 6 scored rubrics and 9 yes/no merge gates in one pass. Typed answers, not numbers guessed
> L195: Works with **any local open-weight model or hosted API** — mix and match System 1 and System 2 engines freely.

## 星数曲线

```mermaid
xychart-beta
    title "dharmeshgurnani/codeotter 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 19
    line [3, 10, 11, 13, 14, 15, 16, 17, 18, 18]
```

2026-11-10 3 → 2026-12-26 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e29a9d96519f` · [字段定义](../../DATASET.md)*
