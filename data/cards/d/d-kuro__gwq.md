# d-kuro/gwq

⭐ 485 · Go · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/d-kuro/gwq) · 个人维护

**Git worktree 命令行管理工具，面向并行开发与 AI 编码工作流**

Go 编写的 CLI 工具，用于创建、切换、删除 Git worktree，通过内置模糊搜索器选择分支与 worktree。功能包括全局 worktree 管理、状态仪表盘、tmux 会话集成、shell 补全与配置文件（全局/本地合并）。README 将多 worktree 隔离目录作为并行运行多个 AI 编码代理的工作流场景：每个代理在独立目录工作以避免合并冲突。支持 macOS/Linux 的 Homebrew 安装与 go install、源码构建。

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

- 内置模糊搜索器选择分支与 worktree
- 状态仪表盘监视所有 worktree 的 git 状态（支持 watch/JSON/CSV）
- tmux 会话集成管理长时运行进程
- 按仓库配置文件复制（copy_files）与 setup_commands 模板命令

## 适用场景

- 同时开发多个功能分支
- 让多个 AI 编码代理在不同 worktree 中并行处理任务
- 在保留主工作区的同时测试变更
- 用 tmux 会话在 worktree 中运行长时进程

## 场景标签

 · 领域:开发者工具/版本控制

## 证据(README 行号)

> L10: - Running parallel AI coding agents on different tasks
> L16: One of the most powerful applications of `gwq` is enabling parallel AI coding workflows. Instead of having a single
> L25: Since each worktree has its own working directory with isolated files, AI agents can work at full speed without mer

## 星数曲线

```mermaid
xychart-beta
    title "d-kuro/gwq 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-18", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 482 --> 487
    line [483, 484, 485, 486, 485, 486, 485, 485]
```

2026-12-04 483 → 2027-01-02 485（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `3574aaf2ded2` · [字段定义](../../DATASET.md)*
