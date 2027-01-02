# danielherrodri/freeshift

⭐ 3 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/danielherrodri/freeshift) · [官网](https://danielherrodri.tech/freeshift/) · 个人维护

**给开发者的编码代理夜间任务队列：逐任务提交、测试把关**

以 Bash + 单个 Python 文件实现的编码代理运行编排工具：用户晚间写好任务队列（JSON），夜间在 VPS 上由 Docker 沙箱中的 CLI 代理逐个执行，每个任务生成一个提交，仅当用户的 verify_cmd 通过才保留，失败则丢弃并给下一个模型附上错误摘要。内置模型池轮换、429 配额退避、单模型隔离熔断、并行 worker、systemd 单元与低磁盘保护；运行在 relay/* 分支的独立克隆上，最终合并始终由人完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任务队列驱动：一个任务一个提交，verify_cmd 通过才保留
- 模型池回退 + 配额退避（429 不消耗尝试次数）
- 单模型隔离与全局熔断，错误摘要反馈给下一个模型
- 并行模式下每任务独立克隆与容器，合并冲突重跑

## 适用场景

- 夜间在 VPS 上让代理批量处理小型指定任务
- 只用免费模型额度跑编码任务，配额耗尽自动轮换
- 让测试决定取舍，早上审查一条分支再合并

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **A night shift for coding agents.** Write a queue of small, specified tasks.
> L21: How freeshift works: you write a queue in the evening; overnight an agent in a Docker sandbox codes each task and y
> L31:  Built for the free models in OpenCode, but any CLI works (Claude Code, Codex, Aider).

## 星数曲线

```mermaid
xychart-beta
    title "danielherrodri/freeshift 星数(近 2 点)"
    x-axis ["2026-12-23", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0942060b6240` · [字段定义](../../DATASET.md)*
