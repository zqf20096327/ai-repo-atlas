# majiayu000/vibeguard

⭐ 42 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/majiayu000/vibeguard) · [官网](https://majiayu000.github.io/vibeguard/) · 个人维护 · 中文 README

**为 Claude Code/Codex/Grok 等编码 agent 安装本地防护钩子的 Rust CLI**

以 Rust 编写的 CLI，向编码 agent 宿主注册原生 Bash 钩子与 Git 钩子：拦截一批破坏性命令拼写（批量 checkout/restore、无路径强制 clean、递归强删根/主目录/系统路径），强制源文件不超过 800 行的限制，并通过 Git pre-push 钩子拒绝删除远端引用、替换已有标签等操作。提供 release 归档一键安装、Homebrew、cargo 与源码构建四种安装途径，附安装诊断（status/uninstall/--dry-run）。权限、沙箱与 agent 循环由宿主自己负责。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 Bash 钩子拦截破坏性命令并记录最近一次观测结果
- 800 行源文件上限在编辑、Bash 调用、提交三个时点强制执行
- Git pre-push 钩子校验提交祖先关系，拒绝远端引用删除与标签替换
- 提供 --dry-run 预览、SHA256 校验安装与 status/uninstall 诊断

## 适用场景

- 为 Claude Code 或 Codex 配置防误删命令的本地防护
- 在团队仓库强制源文件不超过 800 行
- 保护 Git 仓库避免强制推送覆盖已有标签

## 场景标签

 · 领域:开发者工具/编码 agent 基础设施

## 证据(README 行号)

> L3: A Rust CLI for native coding-agent hooks and installation diagnostics.
> L9: VibeGuard does two jobs. Native Bash hooks reject a small set of destructive command spellings and record the latest
> L129: |Before an edit|`Write`, `Edit`, `MultiEdit`|Claude Code|The edit is refused|`install claude`|

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/vibeguard 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 41 --> 44
    line [43, 42, 42]
```

2026-11-27 43 → 2026-12-26 42（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `262ef9264312` · [字段定义](../../DATASET.md)*
