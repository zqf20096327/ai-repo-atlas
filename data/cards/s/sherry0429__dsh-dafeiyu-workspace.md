# sherry0429/dsh-dafeiyu-workspace

⭐ 6 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/sherry0429/dsh-dafeiyu-workspace) · [官网](https://sherry0429.github.io/dsh-dafeiyu-workspace/) · 个人维护 · 中文 README

**DeepSeek Harness 云工作区插件：跨设备继续开发**

面向 DeepSeek Harness 的云工作区插件，把工作区接入 Git 与云端仓库，使项目不绑定单台电脑。核心机制：工作区映射仓库、任务映射独立分支与 worktree；提供大肥鱼日历记录 TODO 并同步云端，支持生命周期回看；任务完成后可自动创建 GitHub PR / GitLab MR 但不自动合并。Token 存于 DSH 凭据库。2.0 版本不兼容 1.x 数据，无自动迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区对应仓库、任务对应分支与 worktree，支持并行开发
- 日历记录 TODO 并同步云端，可回看工作区与任务生命周期
- 任务完成自动创建 GitHub PR / GitLab MR，不自动合并
- GitHub/GitLab Token 存于 DSH 凭据库，不写入仓库

## 适用场景

- 在另一台电脑上接着之前的开发进度继续工作
- 新想法走新分支，不破坏已有项目
- 用日历管理 TODO 并回顾做过什么

## 场景标签

 · 领域:开发者工具/工作区管理

## 证据(README 行号)

> L27: 云·大肥鱼工作区，让项目在电脑间自由流动。它把 DeepSeek Harness 工作区接入 Git 与云端仓库，让项目不再绑定一台电脑：大肥鱼日历里可以记录 TODO 并同步到大肥鱼日历云端，工作区对应仓库，任务对应分支与 wo
> L31: 1. **换设备，继续做。** 项目不绑定一台电脑。在另一台设备上打开 DeepSeek Harness，注册云工作区，即可从云端仓库继续之前的工作与创意。

## 星数曲线

```mermaid
xychart-beta
    title "sherry0429/dsh-dafeiyu-workspace 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-26 5 → 2026-12-31 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0a3271317be1` · [字段定义](../../DATASET.md)*
