# KrystalUnity/krystal-loop-protocol

⭐ 14 · Python · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/KrystalUnity/krystal-loop-protocol) · [官网](https://krystalunity.com/krystal-loop) · 个人维护

**低成本模型写码+前沿模型审查的编码工作循环与一键运行器**

KLP 是一个 AI 编码工作的循环协议与一键命令运行器：低成本模型在仓库沙箱副本中构建变更，运行器执行用户声明的检查，另一模型家族的审查者读取紧凑上下文包（任务、diff、检查输出）复核，发现项需附带失败探针测试才能确认并触发有界修复，最终输出补丁、可复算回执与决策。在 66 个公开基准任务上报告解决 59 个、单任务 $0.046；要求 Linux/WSL、Python 3.11+、Git 与 bubblewrap，许可证对个人和小企业免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- worker/critic 双模型循环，回执中的数字可用 bench.verify 复算
- 发现项须由失败的探针测试确认，非审查者意见即可触发修复
- 一次 pipx 安装 + klp init/run 即可运行，支持任意 OpenAI 兼容端点
- Semio 协议用类型化消息替代聊天协调多 agent 交接

## 适用场景

- 用低成本模型完成日常编码任务并用前沿模型把关结果
- 复算或用自己的 API key 重跑基准验证成本数据
- 在改动涉及安全、资金等关键能力时用 Critical 路径做能力门禁

## 场景标签

`多智能体` `编码 Agent` `代码审查` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: Krystal Loop Protocol (KLP) is a loop for AI coding work, with a one-command
> L106: - **Models:** any OpenAI-compatible endpoint for the worker and the critic,
> L206: Markdown, and add Semio when several agents share a project.

## 星数曲线

```mermaid
xychart-beta
    title "KrystalUnity/krystal-loop-protocol 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d33e145a225a` · [字段定义](../../DATASET.md)*
