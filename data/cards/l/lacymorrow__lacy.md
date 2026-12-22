# lacymorrow/lacy

⭐ 33 · Shell · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/lacymorrow/lacy) · [官网](https://lacy.sh) · 个人维护

**把自然语言问题路由给已有 AI CLI 的 shell 提示层**

Lacy 是一个运行在 zsh、Bash 4+ 与 fish 中的提示层：按 Enter 时用词表和首词命令判断将输入分流——命令行直接在 shell 执行（不经过模型、不耗 token），问题类输入转发给用户已安装的 AI CLI（claude、codex、gemini、opencode、aider 等），不引入新订阅。通过 `!`/`@` 前缀与 `mode` 命令强制指定去向，zsh 提供实时去向标记。问题携带目录、git 分支、最近命令、退出码及终端可见输出等上下文，可按项关闭。提供 install/curl/npx/brew 安装与 `lacy doctor` 诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 非 AI 的本地分流器：词表与命令首词判断，输入行不意外送达模型
- 复用用户已有的 AI CLI，支持 lash/claude/opencode/gemini/codex/hermes/copilot/goose/aider 或自定义命令
- 上下文随问题携带（目录、git、最近 10 条命令、tmux/iTerm2 等终端输出），可逐项关闭
- `!`/`@` 前缀与 mode shell|agent|auto 控制去向，失败命令可推荐改发给 agent

## 适用场景

- 在终端里问自然语言问题而不切换应用或订阅
- 让命令照常执行、问题交给已有 AI 编码工具处理
- 控制哪些终端上下文信息可以发给 AI 工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Talk to your shell. Commands run in your shell, and questions go to the AI CLI you already have: claude, codex, gemi
> L33: Lacy runs in zsh, Bash 4+ and fish on macOS, Linux and WSL. It works with lash, claude, opencode, gemini, codex, he
> L37: Lacy picks a destination when you press Enter. That step does not use AI. It checks word lists and whether the firs

## 星数曲线

```mermaid
xychart-beta
    title "lacymorrow/lacy 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-17", "2026-12-20", "2026-12-22"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-23 30 → 2026-12-22 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `eb6ecf05f23f` · [字段定义](../../DATASET.md)*
