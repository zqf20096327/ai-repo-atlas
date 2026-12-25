# 488kuroi/magi

⭐ 10 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/488kuroi/magi) · 个人维护

**让三个 AI 编码代理并行工作、互评并合并最优结果的自托管 Web 应用**

自托管的 Web 应用，在同一请求上并行运行三个 AI 编码代理（MELCHIOR/BALTHASAR/CASPER，可分别配置为 Claude Code、Codex 等不同代理与模型），按工作、互评打分、合并、发布到 git 分支、综合回复五步流程产出结果。每个代理在容器内以独立 Linux 用户运行，风险命令等待用户批准；支持多个项目、Linear/Jira 工单集成、内置应用服务运行与操作审计日志。仅支持 Docker 部署，单用户、单会话运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三代理并行工作、互相评审打分并合并最优版本
- 每个 Magus 以独立 Linux 用户运行，隔离文件访问
- 支持 Linear 与 Jira 工单读取/编辑与一键转入评审
- 结果发布到 git 分支 magi/<conversation>，无 git 时手动 Apply

## 适用场景

- 同一编码请求获得三份独立实现并取其最优合并
- 从 Jira/Linear 工单一键发起代理协作任务
- 在隔离沙盒中安全试运行代理生成的应用

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L13: MAGI is a self-hosted web app that runs **three AI coding agents at once** on the same request:
> L29: - **Any agent, any model** per Magus, and for the Synthesizer. API keys are set from the Agents page.

## 星数曲线

```mermaid
xychart-beta
    title "488kuroi/magi 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25"]
    y-axis "stars" 5 --> 11
    line [6, 9, 10, 10]
```

2026-12-21 6 → 2026-12-25 10（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5095f425aed6` · [字段定义](../../DATASET.md)*
