# uiautodev/issuekiller

⭐ 4 · Go · MIT · 推送 2026-12-12 · [GitHub](https://github.com/uiautodev/issuekiller) · 组织维护 · 中文 README

**看板式守护进程：从 GitHub issue 驱动编码 agent 自动开 PR 并合并**

一个 Go 编写的守护进程，监视 GitHub 仓库的 issue，调用外部编码 agent CLI（opencode、Claude Code、Codex、Pi、Oh My Pi）完成计划→实现→测试→截图→开 PR→squash 合并的流程，全程由 issue 评论驱动。每个 issue 使用独立 worktree 与分支，agent 自写检查命令并自动修复失败的 CI，PR 打开前有多轮只读自审；提供静态二进制、Web 看板（SvelteKit）与桌面应用，支持多仓库隔离队列、内置 GitHub Device Flow 登录、定时发布和 diff 安全扫描。运行需要 git、一个编码 agent CLI 和 shell。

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

- issue 评论（含中文命令与 👍）驱动 agent 规划、实现、修复 CI 并合并 PR
- 每 issue 独立 worktree/分支，主工作目录不被触碰，重启可恢复
- 多仓库各自独立 agent/模型/队列，互不阻塞；可选定时 GitHub release 发布
- review 前对 diff 做确定性安全扫描，命中恶意规则的 PR 不执行任何测试

## 适用场景

- 积压的 issue 想让 agent 自动规划、实现并提交 PR
- 不想手动盯 CI 失败和分支冲突的维护者
- 需要多仓库并行自动化且互不阻塞的团队

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: Watch GitHub issues and let a coding agent (opencode, Claude Code, Codex,
> L9: squash-merge them, driven entirely from issue comments.
> L64: - **Multi-repo, no cross-blocking.** Each repository has its own agent, model,

## 星数曲线

```mermaid
xychart-beta
    title "uiautodev/issuekiller 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-05 3 → 2026-12-12 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2ecbbf2c969b` · [字段定义](../../DATASET.md)*
