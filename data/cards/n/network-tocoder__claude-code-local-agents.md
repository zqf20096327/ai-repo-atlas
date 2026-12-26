# network-tocoder/claude-code-local-agents

⭐ 3 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/network-tocoder/claude-code-local-agents) · 组织维护

**在单张 16GB GPU 上用 Claude Code 编排三个本地 Qwen4 编码 agent**

提供一套本地多 agent 编码流水线的脚本与规则文件：Claude Code 作为编排器读取项目、拆分任务、写任务文件并运行评审，从不直接写代码；三个 Qwen4 worker 通过 delegate.sh 后台并行写码，judge 目录内置固定检查项验证产出。依赖 Basalt 引擎的并发槽位设置（--max-running 3）实现三路同时生成。附带团队实际运行产出的两个应用、任务文件与视频讲解。运行需 NVIDIA Blackwell 卡、约 64GB 系统 RAM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude Code 仅编排规划，worker 代码由本地 Qwen4 生成
- delegate.sh 桥接脚本后台启动 worker 并即时返回
- judge 固定检查项验证结果，worker 不能仅声称完成
- 引擎三槽位并发使三个 worker 同时写码

## 适用场景

- 在一张消费级 GPU 上并行运行多个本地编码 agent
- 用规则与契约文件约束多 agent 分工与文件所有权
- 复现或替换任务让本地 agent 团队从 brief 构建应用

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: Claude Code plans the work. Three Qwen4 agents write the code at the same time, on one 16GB card. A judge checks ev
> L21: Claude Code (cloud orchestrator)     reads the project, writes task files, runs the judge, never writes code
> L29: |Orchestrator rules|`CLAUDE.md`|Never write code. Split the work, start all workers at once, run the judge, send fa

## 星数曲线

```mermaid
xychart-beta
    title "network-tocoder/claude-code-local-agents 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `96a7e6c89a18` · [字段定义](../../DATASET.md)*
