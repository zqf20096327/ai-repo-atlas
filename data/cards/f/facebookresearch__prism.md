# facebookresearch/prism

⭐ 6 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/facebookresearch/prism) · 组织维护

**评测 AI 研究负载下共享 POSIX 文件系统的基准套件**

PRISM 是面向 AI 研究集群中共享 POSIX 文件系统的供应商中立基准套件：在单节点或多节点上运行真实文件访问模式（数据加载读取、分布式 checkpoint 写入、conda/Python import 的元数据密集调用、coding agent 的小文件操作），验证 POSIX 保证（close-to-open、原子替换、文件锁互斥），并将测量与检查写入 JSON 记录，可生成 CSV 与静态仪表盘。判定阈值由用户在 qualification plan 中自行编写，套件不内置面向特定厂商的默认阈值。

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

- 38 个基准覆盖元数据、数据吞吐、研究工作流、checkpoint、POSIX 保证与 agent/swarm 家族
- 基准内置验证步骤，文档列出各基准可捕获的植入故障（如 lost_write）
- 每 job 输出 JSON 记录（含延迟直方图与挂载选项），prism report 生成 CSV 与静态仪表盘
- 不内置存储阈值，pass/fail 边界由用户在 plan 中定义

## 适用场景

- 对比两个挂载配置或两种文件系统在研究工作负载下的表现
- 判断一个集群的共享存储是否满足实验室工作流的预期
- 多节点环境下验证文件锁与跨客户端可见性等 POSIX 保证
- 测量 coding agent 群体共享存储下的小文件与 git worktree 操作耗时

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: PRISM is a vendor-neutral benchmark for shared POSIX filesystems used in AI research. It runs realistic file-access 
> L7: AI research clusters tend to keep a lot of state on shared filesystems: datasets, checkpoints, conda environments, g
> L56: |agent.session|Agent (experimental)|`agent.session` measures how the storage handles many coding agents at once, ea

## 星数曲线

```mermaid
xychart-beta
    title "facebookresearch/prism 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-10", "2026-12-19", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-06 3 → 2026-12-29 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `27b26bf13ad4` · [字段定义](../../DATASET.md)*
