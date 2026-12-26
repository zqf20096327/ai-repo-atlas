# kartikayverma56/make-no-mistakes-twice

⭐ 7 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kartikayverma56/make-no-mistakes-twice) · [官网](https://github.com/kartikayverma56/make-no-mistakes-twice#readme) · 个人维护

**帮助 AI 编程工具团队避免重复已修复过的 bug**

读取仓库 git 历史识别反复出现的错误模式，生成 trap 与正则 guard 规则，存入 .mnmt/ 目录并提交共享。通过 mnmt init 为 Claude Code、Codex CLI、Gemini CLI、Cursor 等工具注入 hooks，并向 Copilot/Windsurf/Aider 类工具写 AGENTS.md；同时提供 git pre-commit hook 检查暂存行。编码时仅命中规则时消耗 token；学习阶段需调用模型读取 diff（可用 API key、已有 AI CLI 登录或本地 Ollama）。不替代代码评审、QA 与 lint。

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

- 从 git 历史学习重复错误，生成 trap 与 replay 验证过的 guard
- 一次 init 为多种 AI 编程工具注入 hooks 并生成 git pre-commit hook
- 支持 API key、已有 AI CLI 或本地 Ollama 多种学习方式，hooks 零网络调用
- 提供 mnmt backtest 在仓库自身历史上度量规则有效性

## 适用场景

- 让团队各 AI 编程工具共享同一份错误模式清单
- 在 CI 用 mnmt check --base origin/main 检查代码
- 用本地模型学习，代码不出本机

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L8: **Stop your AI coding agent from repeating the bugs your team already fixed.**
> L11: and checks every new edit against them, whether it comes from Claude Code, OpenAI Codex, Gemini CLI,
> L146: |`mnmt init`|Add the hooks to every AI tool found, plus the git pre-commit hook|

## 星数曲线

```mermaid
xychart-beta
    title "kartikayverma56/make-no-mistakes-twice 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-18", "2026-12-26"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-12 5 → 2026-12-26 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c01f7e880cf0` · [字段定义](../../DATASET.md)*
