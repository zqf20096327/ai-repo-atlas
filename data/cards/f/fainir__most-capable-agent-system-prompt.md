# fainir/most-capable-agent-system-prompt

⭐ 901 · Shell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**让编码代理自建自改进 agent 系统的系统提示词**

一份可直接粘贴的系统提示词，供使用 Claude Code、Codex、Cursor 等编码代理的用户使用：粘贴后指示代理为通用计算机工作搭建一套可长期运行的 agent 系统，包含任务图、验证机制、基于文件的记忆（AGENTS.md/tasks.md 等）、评测、治理与自改进循环。支持作为现有代理的 harness 包装或从零构建，并给出 BUILD ORDER 构建顺序与首个端到端闭环验证里程碑。README 还提供终端复制命令与多项练习任务。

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

- 粘贴即用的系统提示词，指示代理立即开始搭建 agent 系统
- 文件式项目操作系统（AGENTS.md、plan.md、tasks.md 等）使任意兼容代理可续接工作
- 首个里程碑要求证明完整闭环：目标→任务图→执行→验证→记忆更新
- 提供 macOS/Linux 终端复制命令与 CSV 清理等入门练习

## 适用场景

- 让编码代理为自己搭建带记忆与验证的长任务 agent 系统
- 解决代理会话间遗忘进度、未经检查即宣告完成的问题
- 让代理团队按统一规则续接同一项目的长期工作

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L13: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once 
> L96: 2. Start your agent in an empty folder (or in the repo you want it to extend) and paste the prompt as your first me

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 888 --> 902
    line [889, 890, 891, 893, 895, 896, 898, 900, 901, 901]
```

2026-11-23 889 → 2026-12-22 901（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e902e69b68d3` · [字段定义](../../DATASET.md)*
