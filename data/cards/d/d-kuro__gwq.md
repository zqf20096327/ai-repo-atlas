# d-kuro/gwq

⭐ 486 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/d-kuro/gwq) · 个人维护

**面向并行 AI 编码工作流的 Git worktree 管理 CLI**

用 Go 编写的 CLI 工具，管理同一仓库的多个 Git worktree：通过模糊选择器创建、切换、删除 worktree，提供全局 worktree 管理、状态仪表盘、tmux 会话集成、shell 补全与集成。支持按仓库配置文件复制与环境初始化命令，目录按 URL 层级组织避免命名冲突。README 将多 worktree 并行运行多个 AI 编码 agent 列为主要使用场景之一；需 Git 2.5+，PowerShell 不支持 shell 集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模糊选择器界面创建/切换/删除 worktree
- 跨仓库全局 worktree 管理，基于文件系统扫描无需注册表
- 状态仪表盘与 tmux 持久会话集成
- 按仓库配置 copy_files 与 setup_commands 自动初始化

## 适用场景

- 在多个 worktree 中同时运行多个 AI 编码 agent 处理不同任务
- 同时开发多个功能分支且互不干扰
- 在开发新功能的同时审查其他分支代码

## 场景标签

 · 领域:开发者工具/版本管理

## 证据(README 行号)

> L10: - Running parallel AI coding agents on different tasks
> L16: One of the most powerful applications of `gwq` is enabling parallel AI coding workflows. Instead of having a single
> L354: For a powerful development workflow, you can integrate `gwq` with ghq (repository manager) and fzf (fuzzy finder).

## 星数曲线

```mermaid
xychart-beta
    title "d-kuro/gwq 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-25"]
    y-axis "stars" 482 --> 487
    line [483, 484, 485, 486, 485, 486, 486]
```

2026-11-26 483 → 2026-12-25 486（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `11dfb12b0e0d` · [字段定义](../../DATASET.md)*
