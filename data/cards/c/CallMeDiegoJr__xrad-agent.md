# CallMeDiegoJr/xrad-agent

⭐ 35 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/CallMeDiegoJr/xrad-agent) · 个人维护

**为多模型编码 agent 分配五个固定角色以降低审查成本的技能**

以 Agent Skill 形式发布的模型角色分派工具：读取 OpenCode、Claude Code、Codex 的配置文件与已装 CLI，检测可用模型，按价格、能力与模型家族打分，为 PRIMARY/CREATIVE/TECHNICAL/SUPERVISOR/ECO 五个角色推荐模型并导出对应配置文件（JSONC/settings/profile/Markdown）。维护者自述可将日常任务交给便宜模型、限制高级审查轮数，从而降低约 86% 成本。零第三方依赖，需 Python 3.9+；scripts/ 提供 no-LLM 确定性路径。成本数字来自维护者自身配置，README 提醒自行核对价格。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测 OpenCode/Claude Code/Codex 配置并按价格、能力、家族为五个角色推荐模型
- 导出 OpenCode JSONC、Claude Code settings/agent 文件、Codex profile 等配置
- 审查座位输出上限封顶，防止审查轮次 token 失控
- 零依赖，scripts/ 提供无需 LLM 的确定性路径，94 项测试

## 适用场景

- 为已有的多模型 agent 环境自动分配便宜模型与强模型的分工
- 压低编码 agent 互相审查时的 token 开销
- 导出多运行时配置，把角色建议交给编排器使用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L36: `xrad-agent` runs nothing; your current environment already runs the agents. It only helps answer one question: **w
> L79: 1. **Detect** — reads the config files for OpenCode, Claude Code, and Codex. It sees the names of key-related envir
> L80: 2. **Recommend** — scores models on price, capability, and family, then proposes a model for each role. For SUPERVI

## 星数曲线

```mermaid
xychart-beta
    title "CallMeDiegoJr/xrad-agent 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 27 --> 36
    line [28, 30, 31, 32, 33, 34, 35, 35]
```

2026-12-10 28 → 2026-12-26 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `8ed70130b7df` · [字段定义](../../DATASET.md)*
