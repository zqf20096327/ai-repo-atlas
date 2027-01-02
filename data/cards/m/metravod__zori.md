# metravod/zori

⭐ 7 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/metravod/zori) · 个人维护

**本地可视化 DAG 控制台：编排、运行与比较 CLI 编码 Agent**

本地优先的 Rust CLI 与内嵌 Web 控制台，用于编排用户已有的 CLI 编码代理（Codex、Claude Code、OpenCode、Qwen Code、Devin 等，支持经 harnesses.yml 接入自定义 CLI）。核心机制：以隔离 Git worktree 运行并行代理、输出与补丁沿 DAG 边自动向下游流转、看门狗重试与人工介入队列、Compare/Derby 盲评审比较多个代理的产出；每次运行在 zori-runs/ 下保留完整溯源。默认绑定 127.0.0.1 且代理权限提示被绕过，暴露公网需自建密码与 HTTPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化画布设计 DAG 工作流，图以可移植 flow 文件保存并可 headless 重放
- 每个任务在隔离 Git worktree 中运行，结果以 patch 与分支落盘
- Derby 盲评审：多代理同一规范并行实现，按测试结果匿名评分
- 手机布局支持审批、重跑与全屏查看运行

## 适用场景

- 把同一规格交给多个编码代理并行实现并盲评补丁
- 将规划、实现、跨模型评审串联成可重放的流水线
- 从手机审批运行中的代理提问与失败节点
- 跨不同模型家族展开架构问题并映射共识与分歧

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L22: zori is a local-first Rust CLI and embedded web console for orchestrating the CLI coding agents you already use — *
> L34: Running several agents in tmux panes works until they need to coordinate. With plain terminals you end up creating 
> L90: For coding tasks, wire the competing arms to a **derby** husky and give it a test or check command. Each arm works 

## 星数曲线

```mermaid
xychart-beta
    title "metravod/zori 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-31 6 → 2027-01-02 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c9a6edc74804` · [字段定义](../../DATASET.md)*
