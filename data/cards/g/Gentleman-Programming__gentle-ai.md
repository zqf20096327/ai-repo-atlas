# Gentleman-Programming/gentle-ai

⭐ 10,082 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Gentleman-Programming/gentle-ai) · [官网](https://gentlemanprogramming.com/gentle-ai/) · 组织维护 · 中文 README

**为已有 AI 编码 agent 配置持久记忆与工作流的工具**

Gentle-AI 是一个对现有 AI 编码 agent 进行配置的开源工具，覆盖 Pi、OpenCode、Claude Code、Codex 等 17 个集成目标。核心组件包括：Engram 持久项目记忆层、ODD 有机驱动开发工作流（按理解与风险确定任务规模）、基于风险分级的 RDD 审查机制、测试优先默认策略，以及技能库、CodeGraph、安全拒绝清单、配置备份等附属组件。通过 `gentle-ai` 二进制读取磁盘状态并返回四种工作状态，提供 Homebrew、安装脚本与 Go 源码安装方式；Windows 官方二进制因签名问题暂不可用。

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

- Engram 持久记忆层跨会话保留项目决策上下文
- ODD/RDD 工作流：任务按风险定级，审查深度与风险挂钩
- 17 个 agent 集成，使用各 agent 原生能力，无锁定
- 配置写入前自动快照备份，附带只读健康检查 `gentle-ai doctor`

## 适用场景

- 让 Claude Code/Cursor 等编码 agent 记住项目决策，避免反复重新解释
- 为 agent 编码工作建立统一的工作流与审查流程
- 在新机器上一次性为多个编码 agent 完成配置

## 场景标签

`代码审查` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The deterministic engineering environment for the AI agent you already use.
> L169: Gentle-AI brings its shared workflow to Pi, OpenCode, Claude Code, Codex, and thirteen more agents. Each integrati

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-ai 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 9411 --> 10143
    line [9472, 9512, 9579, 9605, 9617, 9637, 9657, 9686, 9716, 9744, 9763, 9782, 9791, 9846, 9908, 9926, 9947, 9966, 9975, 9991, 10005, 10028, 10042, 10052, 10061, 10074, 10082]
```

2026-11-24 9,472 → 2026-12-23 10,082（+610）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2799a2515ba6` · [字段定义](../../DATASET.md)*
