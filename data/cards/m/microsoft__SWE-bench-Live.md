# microsoft/SWE-bench-Live

⭐ 274 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/microsoft/SWE-bench-Live) · [官网](https://swe-bench-live.github.io/) · 组织维护

**持续更新的多语言多系统 SWE 基准数据集与评测工具**

由微软维护的 SWE-bench 式数据集与配套工具仓库：提供 Hugging Face 上的 Python、MultiLang、Windows 三个任务集，以及评测脚本，用于对 agent 生成的补丁按 SWE-bench 协议执行测试判定；另提供任务创建源码（RepoLaunch 自动构建可执行容器环境、Change2Task 从合并 PR 反推任务），支持为 RFT/RL 定制任务。数据集每月更新，lite/verified 划分保持冻结以保证榜单可比。要求提交时附带完整 rollout 轨迹以核验合规。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动更新、多语言（8 种）、多操作系统（含 Windows/powershell）的 SWE 任务集
- 评测脚本按 SWE-bench 协议在 Docker 容器中验证 agent 补丁
- RepoLaunch 与 Change2Task 自动化任务与环境创建
- 每月新增 50 条已验证 issue，lite/verified 划分冻结

## 适用场景

- 评测我的 coding agent 在真实 GitHub issue 上的解决率
- 为 RL/RFT 训练批量生成带可执行沙箱的 SWE 任务
- 在多语言代码库上对比模型表现并提交榜单

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L20: SWE-bench-Live is the **first automatically-updating, multi-language and multi-os** SWE task set designed for agent
> L21: 1. The **evaluation script** to evaluate the prediction patches of your agent on our public huggingface datasets: _

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/SWE-bench-Live 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 264 --> 275
    line [265, 266, 270, 269, 270, 272, 273, 274, 274]
```

2026-11-27 265 → 2026-12-26 274（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `08889a74fea8` · [字段定义](../../DATASET.md)*
