# AndPuQing/gflow

⭐ 112 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AndPuQing/gflow) · [官网](https://runqd.com) · 个人维护

**单机 GPU 任务调度器：给共享工作站提供 Slurm 式排队**

用 Rust 实现的轻量级单 Linux 机器任务调度器，为共享 GPU 工作站和实验室服务器提供类 Slurm 工作流，无需搭建集群。支持提交带 GPU 数量、时限、依赖、数组与优先级的命令或脚本，提供 gbatch/gqueue/gjob 等小体量 CLI 用于查看、附加、取消和恢复任务；多账户通过 gflowd up --share / join / approve 共享队列，任务以提交者账户运行，可选 systemd 用户服务实现登录自启与崩溃恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单机队列调度，支持 GPU 数、时限、依赖、任务数组与优先级
- 多账户共享队列：队列所有者审批后任务以各提交者账户运行
- systemd 用户服务安装可实现登录自启与崩溃自动恢复
- 可作本地 MCP 服务器接入 Claude Desktop/Claude Code/Codex/Cursor

## 适用场景

- 实验室共享 GPU 服务器上排队管理训练任务
- 个人工作站按依赖关系批量跑脚本
- 让 Claude Code 等工具通过 MCP 提交和查询调度任务

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: `gflow` is a lightweight scheduler for a single Linux machine. It brings a Slurm-like workflow to shared GPU workst
> L73: `gflow` can also run as a local MCP server for Claude Desktop, Claude Code, Codex, Cursor, and similar tools:

## 星数曲线

```mermaid
xychart-beta
    title "AndPuQing/gflow 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-19", "2027-01-02"]
    y-axis "stars" 107 --> 112
    line [108, 109, 110, 111, 111]
```

2026-12-03 108 → 2027-01-02 111（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `ca4329f4d3ce` · [字段定义](../../DATASET.md)*
