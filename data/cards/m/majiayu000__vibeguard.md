# majiayu000/vibeguard

⭐ 43 · Rust · MIT · 推送 2026-11-26 · [GitHub](https://github.com/majiayu000/vibeguard) · [官网](https://majiayu000.github.io/vibeguard/) · 个人维护 · 中文 README

**为 Claude Code/Codex 等 agent 安装 Bash/Git 钩子与诊断的 CLI**

Rust 编写的 CLI，为 Claude Code、Codex、Grok 等编码 agent 宿主注册原生钩子：拦截少量破坏性 Bash 命令拼写、记录最近一次命令结果、通过 Git pre-push/pre-commit 钩子校验提交祖先关系并执行源文件 800 行上限规则。提供 release 归档一键安装（校验 SHA256SUMS）、源码构建、安装状态检查与卸载，宿主自身的权限、沙箱与 agent 循环仍由宿主管理。Windows 原生安装（Claude Code + Git Bash）为实验性，且仅覆盖 Bash 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Bash PreToolUse 钩子拦截批量 git checkout/restore、强制 git clean、根/主目录递归删除等拼写
- Git pre-push 拒绝远程 ref 删除、既有 tag 替换，分支要求 fast-forward 与直接 commit 目标
- 800 行源文件上限在编辑前、Bash 调用后、提交时三个环节应用
- install --dry-run 预览文件变更与钩子命令，status/uninstall 管理集成

## 适用场景

- 给团队所有 Git 仓库统一加源文件 800 行上限的提交检查
- 防止编码 agent 执行批量回滚或递归强删等破坏性命令
- 检查并清理 Claude Code v1 遗留钩子的升级迁移

## 场景标签

 · 领域:开发者工具/agent 工程化

## 证据(README 行号)

> L3: A Rust CLI for native coding-agent hooks and installation diagnostics.
> L9: VibeGuard does two jobs. Native Bash hooks reject a small set of destructive command spellings and record the latest
> L11: DeepSeek Harness users can load the DSH Bash adapter. It calls this Rust runtime, routes policy blocks through DSH'

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/vibeguard 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-12-03"]
    y-axis "stars" 42 --> 45
    line [44, 43, 43]
```

2026-10-31 44 → 2026-12-03 43（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6b691d0c1eb4` · [字段定义](../../DATASET.md)*
