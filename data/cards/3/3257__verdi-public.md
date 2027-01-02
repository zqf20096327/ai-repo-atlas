# 3257/verdi-public

⭐ 3 · Swift · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/3257/verdi-public) · 个人维护

**用 AI 审查 GitHub PR 的原生 macOS 应用**

Verdi 是一款原生 macOS 应用，用于协助审查 GitHub 拉取请求：粘贴 PR 链接即可批量启动审查，应用把 PR 检出到 git worktree 供 agent 读取本地真实代码，逐条产出发现（findings），用户逐条保留或跳过，确认后才发布到 GitHub。支持 5 种审查配置（Quick 到 Exhaustive）、每仓库独立的 provider 与规则配置、审查记忆、后续提交的增量复审，并提供 verdi 命令行工具驱动运行中的应用。当前无打包下载，需从源码构建，依赖 macOS 14+、Xcode、已登录的 GitHub CLI 及至少一个审查 provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- PR 检出为本地 git worktree，agent 读取磁盘上的真实代码
- 用户逐条决定 findings，确认前不向 GitHub 发布任何内容
- 5 种审查配置（Quick/Balanced/Deep/Exhaustive/Security）与每仓库规则页
- verdi 命令行工具可从终端或 agent 驱动运行中的应用

## 适用场景

- 批量审查收件箱里积累的 PR，逐条确认后再发布评论
- 按仓库配置团队审查规则与风险路径
- 让 watcher 在值班日自动检查需要处理的 PR

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  AI-assisted GitHub PR reviews, with you in control.
> L89: - **Your provider.** Claude Code, Codex CLI, or a custom command, app-wide or per repository.
> L216: Verdi has no packaged download yet. You build it from source, which takes a few minutes.

## 星数曲线

```mermaid
xychart-beta
    title "3257/verdi-public 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `602119ec3c85` · [字段定义](../../DATASET.md)*
