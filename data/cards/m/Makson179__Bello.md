# Makson179/Bello

⭐ 452 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Makson179/Bello) · 个人维护

**给编程 Agent 加监督/评审/对抗角色的多模型编排 CLI**

Bello 以 CLI 形式围绕一个 coder 运行编程任务，外围提供四个可独立开关的角色：运行时 supervisor、完成度 reviewer、对抗测试者与本地日志蒸馏器（微调 ModernBERT，压缩工具输出）。每个角色可绑定不同模型与推理档位，来源可为 Codex/Claude Code 订阅或 API provider。附带 Goal mode（按可度量目标持续推进）、NNC 上下文压缩与 Smart Execution 并行工具执行。安装需 Python 3.11+，sandbox 依赖 macOS/Linux 的 bubblewrap 或 Windows 一次性准备；README 中的用量/得分对比为其自报测试数据。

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

- 四个可选角色（supervisor/reviewer/adversary/log distiller）独立开关，各自绑定模型
- log distiller 为本地运行的微调 ModernBERT，压缩工具输出
- Goal mode 与 NNC 上下文压缩支持长任务持续运行
- Codex 与 Claude Code 插件内置配置 advisor，按任务推荐配置

## 适用场景

- 用多个订阅/API 账号混搭模型降低编程 Agent 的用量消耗
- 让 reviewer 与 adversary 独立检查 coder 的产出
- 对有量化目标的任务（如 benchmark 得分）用 Goal mode 持续推进
- 在编程 Agent 内通过插件让 advisor 推荐并执行配置

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: Bello runs a coding task through a coder and four optional parts: a runtime
> L19: model and reasoning effort, from a Codex or Claude Code subscription or from
> L120: adversary rounds is a setting. Roles can use different providers, including

## 星数曲线

```mermaid
xychart-beta
    title "Makson179/Bello 星数(近 18 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09"]
    y-axis "stars" 167 --> 535
    line [197, 222, 243, 268, 294, 318, 353, 371, 398, 412, 424, 443, 458, 478, 505, 503, 451, 452]
```

2026-11-10 197 → 2026-12-09 452（+255）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fdc9cce96cdc` · [字段定义](../../DATASET.md)*
