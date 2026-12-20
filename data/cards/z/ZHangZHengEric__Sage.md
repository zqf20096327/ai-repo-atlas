# ZHangZHengEric/Sage

⭐ 1,216 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ZHangZHengEric/Sage) · [官网](https://zhangzhengeric.github.io/Sage/) · 组织维护 · 中文 README

**供开发者运行、评估并迭代优化 agent 的 RSI harness**

Sage 是一个面向 agent 的 RSI（递归自我改进）工具框架：以目标或整理后的使用历史为输入，经 Runner 执行、独立 Evaluator 评分、Tuner 优化与版本选择，保留每个候选版本及其证据，是否采用由用户决定。提供 Desktop（Flutter，含安装包）、Server（多用户 Web 与 Agent Studio）和 Python SDK 三种宿主形态，支持 Skills、MCP、有状态会话、沙箱与审批、多 agent 工作流。README 标注若干边界：Server 仅支持单 worker，本地执行非容器隔离，RSI 只产出候选而不自动激活。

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

- RSI 循环：执行、独立评估、优化与版本选择，保留候选与证据
- 三种宿主：Desktop 桌面端、Server/Agent Studio、Python SDK 嵌入
- 支持 Skills、MCP 服务、工具策略与沙箱、会话持久化与暂停恢复
- 附带 τ²-bench retail 实验快照（基线 75.000% → 83.125% 通过率）

## 适用场景

- 用任务反馈迭代优化自己的 agent 配置与技能
- 通过 Desktop 或 Server 托管多 agent 会话与工具授权
- 在 Python 应用中嵌入 agent 运行时并编排多 agent 工作流

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Sage is an RSI Agent Harness** for improving agents through task feedback. RSI (Recursive Self-Improvement) start
> L15:  Run · Evaluate · Evolve; Models and Context, Skills and MCP, Stateful Execution, Multi-agent, Sandbox and Approval
> L122: |🖥️ **Multiple hosts**|Use Desktop, Server/Studio, or embed SAgents in your Python application.|

## 星数曲线

```mermaid
xychart-beta
    title "ZHangZHengEric/Sage 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1215 --> 1230
    line [1218, 1219, 1221, 1222, 1223, 1224, 1225, 1226, 1227, 1229, 1225, 1224, 1225, 1226, 1227, 1217, 1216, 1217, 1216]
```

2026-11-21 1,218 → 2026-12-20 1,216（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4d4ca151a067` · [字段定义](../../DATASET.md)*
