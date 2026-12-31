# Gentleman-Programming/gentle-ai

⭐ 10,166 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Gentleman-Programming/gentle-ai) · [官网](https://gentlemanprogramming.com/gentle-ai/) · 组织维护

**为已有 AI 编码 agent 配置记忆、工作流与审查的工具**

一个为用户已有的 AI 编码 agent（Claude Code、Cursor、Codex、OpenCode、Pi 等 17 个集成）写入配置的 CLI 工具：提供 Engram 项目记忆层、ODD 有机驱动开发工作流、按风险分级的 RDD 审查（默认开启，可关闭）、按理由触发的子代理委派规则、技能库、Context7 MCP、CodeGraph 符号图与安全拒绝列表（拦截 ~/.ssh 与 .env）。核心是 gentle-ai 二进制从磁盘状态读取唯一有效下一步，输出 Working/Checking/Ready/Needs decision 四种状态。MIT 许可，macOS 走 Homebrew，Windows 暂从源码安装（官方二进制因签名要求暂不可用）。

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

- Engram 记忆层跨会话保留项目决策上下文
- ODD 工作流按可恢复性而非文件数决定任务规模
- RDD 审查按风险分级（被动/中等/4R），默认开启可关闭
- 17 个 agent 集成，各用其原生能力，无锁定

## 适用场景

- 让编码 agent 跨会话记住项目决策，不用每天重新解释
- 为小改动与大型授权工作分别配置轻量/可恢复的流程
- 按风险等级对 agent 完成的变更做比例化审查
- 在多个编码 agent 间共享同一套工作流配置

## 场景标签

`工作流自动化` `代码审查` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The deterministic engineering environment for the AI agent you already use.
> L169: Gentle-AI brings its shared workflow to Pi, OpenCode, Claude Code, Codex, and thirteen more agents. Each integrati
> L151: A model that guesses the next step guesses differently tomorrow, and differently again for your teammate. That is 

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-ai 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9638 --> 10214
    line [9686, 9716, 9744, 9763, 9782, 9791, 9846, 9908, 9926, 9947, 9966, 9975, 9991, 10005, 10028, 10042, 10052, 10061, 10074, 10082, 10098, 10107, 10112, 10115, 10119, 10149, 10166]
```

2026-12-02 9,686 → 2026-12-31 10,166（+480）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `fd184921123c` · [字段定义](../../DATASET.md)*
