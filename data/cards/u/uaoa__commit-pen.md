# uaoa/commit-pen

⭐ 19 · TypeScript · MIT · 推送 2026-11-03 · [GitHub](https://github.com/uaoa/commit-pen) · 个人维护

**VS Code 插件：一键读取 Git diff 生成提交信息**

Commit Pen 是 VS Code 扩展，读取仓库 diff 后通过本机已登录的 Claude Code CLI（或 Anthropic API）生成提交信息并填入 Source Control 输入框。支持 Conventional Commits、自定义提示模板、单行/多行输出、四种语言、Haiku/Sonnet/Opus 模型选择与多仓库识别；API key 存于 OS secret storage。要求 VS Code 1.75+ 与 Git 仓库，需 CLI 已安装登录或提供 API key。为独立社区项目，与 Anthropic 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 优先使用本地 Claude Code CLI，无需单独 API key，API 作为回退
- CLI 自动探测：PATH、Claude Code 扩展自带二进制、shell profile、常见安装路径，支持 WSL/Remote-SSH/dev containers
- 可配置提交风格与自定义提示模板（{diff}/{stats} 占位符），支持带反馈重新生成
- 支持英文/韩文/乌克兰文/中文提交信息与多仓库上下文识别

## 适用场景

- 在 VS Code 里一键生成符合 Conventional Commits 的提交信息
- 多仓库工作区中为当前点击的仓库生成提交信息
- 团队有自有提交格式时用自定义模板生成

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: Commit Pen writes Git commit messages for you. It reads the diff of your repository, sends it to Claude through the
> L19: - **CLI first, API as a fallback.** Uses the local Claude Code CLI when it is available, so no separate API key is 
> L47: 1. Install **Commit Pen** from the VS Code Marketplace.

## 星数曲线

```mermaid
xychart-beta
    title "uaoa/commit-pen 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f433e2a41dcc` · [字段定义](../../DATASET.md)*
