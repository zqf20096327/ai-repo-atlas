# majiayu000/vibeguard

⭐ 42 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/majiayu000/vibeguard) · [官网](https://majiayu000.github.io/vibeguard/) · 个人维护 · 中文 README

**为 Claude Code/Codex/Grok 加 Bash 钩子与诊断的 Rust CLI**

Rust 编写的 CLI，为编码 agent 宿主（Claude Code、Codex、Grok）注册原生 Bash 钩子：拦截一组破坏性命令拼写并记录最近执行结果，另提供 800 行源码文件上限规则（编辑前拒绝、Bash 调用后提示、提交时拒绝三点检查）与可选的 Git pre-push 祖先校验钩子。安装经发布归档（SHA256 校验）、Homebrew、Cargo 或源码构建；宿主拥有权限、沙箱与 agent 循环。Windows 原生安装为实验性，仅覆盖 Claude Code 的 Bash 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Bash 钩子拒绝破坏性命令并记录最近执行结果
- 800 行文件上限在编辑/Bash/提交三点强制执行
- install --dry-run 预览文件变更与钩子命令
- 支持 Claude Code、Codex、Grok 与 DeepSeek Harness 适配器

## 适用场景

- 阻止 AI 编码助手执行破坏性 shell 命令
- 给团队仓库加 800 行源码文件上限的提交钩子
- 诊断与清理 agent 宿主的钩子安装状态

## 场景标签

 · 领域:开发者工具/agent 工程

## 证据(README 行号)

> L3: A Rust CLI for native coding-agent hooks and installation diagnostics.
> L9: VibeGuard does two jobs. Native Bash hooks reject a small set of destructive command spellings and record the latest
> L17: Preview the changes for Claude Code. For Codex or Grok, replace `claude` with `codex` or `grok` in both commands. T

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/vibeguard 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-25", "2026-12-30"]
    y-axis "stars" 41 --> 44
    line [43, 42, 42]
```

2026-12-01 43 → 2026-12-30 42（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a28b06661d8d` · [字段定义](../../DATASET.md)*
