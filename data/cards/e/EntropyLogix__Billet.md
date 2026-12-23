# EntropyLogix/Billet

⭐ 6 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/EntropyLogix/Billet) · [官网](https://billet.entropylogix.com) · 组织维护

**给开发者与编码 Agent 用的文件式 issue 跟踪与项目记忆工具**

以纯 Markdown + YAML frontmatter 文件存于 .blt/ 目录的 issue 跟踪器，无数据库与服务，随仓库走。CLI 命令 blt 提供 proposed→open→claimed→review→closed 五状态生命周期、依赖与认领流程、blt remember/recall 的项目记忆读写、MCP 命令与 blt-loop 审查循环。人类可不经 CLI 直接读文件；审批、关闭等决策默认保留给人。提供 shell/Homebrew/PowerShell/cargo 安装与源码构建，支持 linked worktree 与 BLT_DIR 定位注册表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- issue 为纯 Markdown 文件，无数据库、无托管服务
- blt remember/recall 在仓库内维护项目记忆，blt start 注入完整记忆
- blt-loop 为编码 Agent 提供审查循环，可 --no-loop 跳过
- 支持 BLT_DIR、Git linked worktree 重定向与 MCP 命令

## 适用场景

- 让编码 Agent 与人在同一仓库内跟踪任务与审查结果
- 在仓库里记录团队或 Agent 需要长期记住的项目事实
- 替代托管 issue 平台、希望记录随代码 checkout 分发的场景

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Billet (command `blt`) is a file-based issue tracker and project memory for
> L31: blt-loop. blt-loop needs `git` and `jq`. Add `--no-loop` after `sh -s --` to
> L119: blt-loop skill for all agents and the `blt-loop` command next to `blt`. If that

## 星数曲线

```mermaid
xychart-beta
    title "EntropyLogix/Billet 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-07 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `5ae8ea68e869` · [字段定义](../../DATASET.md)*
