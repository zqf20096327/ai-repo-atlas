# MontrealAI/AGIJobsv0

⭐ 69 · JavaScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/MontrealAI/AGIJobsv0) · [官网](https://montrealai.github.io/AGIJobsv0/) · 组织维护

**为 agent 任务的发布、审查与结算提供链上合约与工具集**

AGI Jobs v0 将任务合约、agent 网关、验证器、操作者控制台、编排与演示组合为一个生态：任务方发布带边界的工作订单，worker 提交凭证，审查者核对产物哈希并记录验收结论，验证器对链/轮次/结果做判定，最终按规则结算。合约部署在 Ethereum 主网，共享 $AGIALPHA 代币（18 decimals）。提供 Hardhat 部署脚本、npm 命令行治理工具（暂停、参数重配、升级队列）及本地演练流程；主网全部受管模块处于暂停状态，实盘运行需另行授权与资格审核。提供英文/法语引导页与浏览器演示。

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

- 25 个 Jobs 合约与 5 个 Alpha 合约的主网部署快照与源码溯源记录
- npm 治理命令：暂停/恢复、参数矩阵、升级队列、所有者仪表盘
- 凭证审查与验证器流程，含本地生产演练脚本 production:rehearse
- computer-work 集成将已准入任务接入隔离的 OpenClaw worker

## 适用场景

- 为可验证的数字任务发布工作订单并按规则结算
- 本地演练合约部署与治理命令流程
- 对 worker 提交的产物做字节级凭证核对

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L48: AGI Jobs v0 (v2) brings together job contracts, agent gateways, validators, operator consoles, orchestration, simul
> L62: **Coordinate computer-based work:** the computer-work integration connects admitted jobs to isolated OpenClaw worke

## 星数曲线

```mermaid
xychart-beta
    title "MontrealAI/AGIJobsv0 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 67 --> 70
    line [68, 69, 68, 69, 69]
```

2026-10-27 68 → 2026-11-29 69（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `1f7e4a791341` · [字段定义](../../DATASET.md)*
