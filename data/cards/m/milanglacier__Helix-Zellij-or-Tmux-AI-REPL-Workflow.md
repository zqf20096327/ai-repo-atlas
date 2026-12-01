# milanglacier/Helix-Zellij-or-Tmux-AI-REPL-Workflow

⭐ 47 · Shell · GPL-3.0 · 推送 2026-11-07 · [GitHub](https://github.com/milanglacier/Helix-Zellij-or-Tmux-AI-REPL-Workflow) · 个人维护

**为 Helix 用户提供 AI 补全与 REPL/终端复用器集成的 shell 脚本工作流**

围绕两个 shell 脚本构建的开发工作流集成：haico 为 Helix 编辑器提供 AI 代码补全，支持 OpenAI、Gemini、Codestral、OpenAI-FIM 与 Claude API；qantara/zqantara/tqantara 在 Zellij 或 Tmux 中桥接 Helix 与 REPL 及 AI CLI 工具，支持 bracketed paste、标签页/浮动窗格/命名窗格定位；symbol-search 提供工作区级符号补全。依赖极少，仅需 jq 与标准 Unix 工具。安装方式为 clone 仓库后将 bin/ 下脚本复制到 PATH，需配置 API key 并要求 Zellij 或 Tmux 3.8+ 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- haico 支持 OpenAI/Gemini/Codestral/FIM/Claude 多提供商补全
- qantara 自动检测 Zellij/Tmux 并路由到对应后端
- bracketed paste 支持标签页、浮动窗格与命名窗格定位
- symbol-search 支持 ctags/ripgrep/fzf 并可回退到纯 Unix 工具

## 适用场景

- 在 Helix 中通过按键调用 AI 代码补全
- 在 Zellij/Tmux 中把代码发送到 Python/R/Shell REPL 执行
- 在编辑器内集成 Aider、Claude Code 等 AI CLI 工具

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: - **`haico`** - AI-powered code completion for Helix editor supporting OpenAI,
> L12: - **`qantara`** - Smart REPL bridge router that detects Zellij or Tmux and forwards
> L78: - Minimal dependencies: Only requires `jq` and standard Unix tools

## 星数曲线

```mermaid
xychart-beta
    title "milanglacier/Helix-Zellij-or-Tmux-AI-REPL-Workflow 星数(近 3 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-12-01"]
    y-axis "stars" 46 --> 49
    line [48, 47, 47]
```

2026-10-29 48 → 2026-12-01 47（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `c062732fe67b` · [字段定义](../../DATASET.md)*
