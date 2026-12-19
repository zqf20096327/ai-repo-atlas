# Makson179/Bello

⭐ 451 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Makson179/Bello) · 个人维护

**为编码 agent 提供监督/评审/对抗角色编排以降低用量的 CLI 工具**

Bello 将一个编码任务交给 coder 执行，并在其外层提供四个可独立开关的角色：运行时监督者（拦截高风险命令、纠偏、重启失败运行）、完成评审者、对抗测试者和本地日志蒸馏器（微调的 ModernBERT，本地压缩工具输出）。各角色可用不同模型，支持 Codex/Claude Code 订阅、ACP harness 或 API provider，多 agent 并行与互相检查。Goal 模式按可测量目标持续运行，NNC 压缩历史上下文。安装为 pipx，Linux 依赖 bubblewrap 沙箱，Windows 需一次性沙箱准备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- coder 外四个可选角色（监督/评审/对抗/日志蒸馏）可独立开关，各自使用独立模型
- 本地运行的微调 ModernBERT 日志蒸馏器压缩工具输出
- Goal 模式按可测量目标持续运行并记录 GOAL_MAP.md
- NNC 将旧对话历史压缩为摘要以支持长任务

## 适用场景

- 用已有的 Codex/Claude Code 订阅降低每周用量
- 让多个模型并行编码并互相检查结果
- 对有可量化目标的任务持续迭代到评审通过
- 压缩冗长工具输出以降低 API 等效成本

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: Bello runs a coding task through a coder and four optional parts: a runtime
> L21: Antigravity), or from an API provider. The four components can be enabled or

## 星数曲线

```mermaid
xychart-beta
    title "Makson179/Bello 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 403 --> 514
    line [412, 424, 443, 458, 478, 505, 503, 451, 452, 453, 452, 451, 451]
```

2026-11-20 412 → 2026-12-19 451（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b4e9ad8115cb` · [字段定义](../../DATASET.md)*
