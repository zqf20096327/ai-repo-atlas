# iloveitaly/llm-ide-rules

⭐ 13 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/iloveitaly/llm-ide-rules) · [官网](https://github.com/iloveitaly/llm_ide_rules) · 个人维护

**为 AI 编码助手集中管理并转换指令规则文件的 CLI**

一个命令行工具，用于下载集中维护的 LLM 提示指令，并在多个 AI 编码助手的格式之间进行 implode/explode 转换，覆盖 Cursor、Claude Code、GitHub Copilot、OpenCode、Codex、Antigravity、Grok 等格式（如 .cursor/rules/*.mdc、.github/copilot-instructions.md、AGENTS.md 等）。支持通过 GITHUB_TOKEN 下载、以标记方式保留本地自定义指令并在更新时合并回填，附带 git diff + gpatch 将项目内改进回收到上游仓库的工作流。安装方式为 uvx 运行；本地开发需 uv、just、zsh、jq。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 IDE 指令格式互转（explode/implode）
- download 命令配合 GITHUB_TOKEN 可访问私有仓库
- 标记机制实现上游更新与本地自定义指令共存
- git diff + gpatch 回收项目内 prompt 改进

## 适用场景

- 在多个项目中复用同一套语言级编码指令
- 切换 IDE 时将现有 rules 转换成目标格式
- 把项目里改进过的 prompt 回收进集中仓库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: This project makes it easy to download prompts and implode/explode them so they can be used by various providers. It
> L47: The `llm-ide-rules` CLI provides commands to manage LLM IDE prompts and rules:
> L18: Different AI coding assistants use different formats for instructions:

## 星数曲线

```mermaid
xychart-beta
    title "iloveitaly/llm-ide-rules 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4110402d6e0e` · [字段定义](../../DATASET.md)*
