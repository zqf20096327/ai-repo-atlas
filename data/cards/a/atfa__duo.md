# atfa/duo

⭐ 19 · Go · MIT · 推送 2026-11-17 · [GitHub](https://github.com/atfa/duo) · [官网](https://xduo.dev/) · 个人维护

**让两个编码 agent 对等协作并安全交付 Git 提交的编排工具**

Duo 以 Go 编写，通过协调两个编码 agent（Austin 与 Tony）完成编码任务，提供 Fast/Goal/Step/Loop 四种工作流：共享计划、独立工作、交叉评审与联合签署。agent 各自在隔离的 Git worktree 中工作，结果交付回起始分支。运行需 Git 与至少一个受支持的 agent CLI，提供 gotui 仪表盘、二维码远程控制，以及 xduo 多实例管理器（Linux/tmux）。支持 macOS/Linux/Windows 与 Termux。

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

- 四种协作工作流：Fast/Goal/Step/Loop，含交叉评审与签署门
- agent 在隔离 Git worktree 中工作，变更经验证门后交付
- /qrcode 二维码远程控制，中继只存储密文
- xduo 支持 tmux 多实例管理与浏览器终端（端口 8787）

## 适用场景

- 让两个编码 agent 制定共同计划并交叉评审后交付代码
- 在队列模式下按步骤推进多个任务并逐步落地
- 通过手机扫码远程给 agent 下发任务或切换模型

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Two peer coding agents, coordinated in isolated Git worktrees and delivered back to your repository.**
> L26: Duo runs on macOS, Linux (Termux on Android included) and Windows (Windows 10 1809+ or newer, which is where the Co

## 星数曲线

```mermaid
xychart-beta
    title "atfa/duo 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-20", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b55d5d4b5501` · [字段定义](../../DATASET.md)*
