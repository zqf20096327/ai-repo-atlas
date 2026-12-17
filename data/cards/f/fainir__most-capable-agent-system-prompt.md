# fainir/most-capable-agent-system-prompt

⭐ 901 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fainir/most-capable-agent-system-prompt) · [官网](https://aiyourwork.chat/guides/lead-follow-up-for-service-companies?utm_source=github&utm_medium=about&utm_campaign=lead-follow-up-demo-en#sample-enquiry) · 个人维护

**给编码 agent 用户的一套系统提示词，指导其构建自改进 agent 系统**

一个可直接粘贴的系统提示词：粘贴到 Claude Code、Codex、Cursor 等编码 agent 中后，agent 会按提示词搭建任务图、验证机制、文件式记忆（AGENTS.md/plan.md/tasks.md 等）、eval harness、审批与预算以及自改进循环，目标是可处理软件工程、科研、数据分析、浏览器与桌面自动化的 agent 系统。使用方式为复制提示词文本，无需安装程序；README 另提供 curl+awk 的终端复制命令，并附 CSV 清理等首个验证任务。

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

- 提示词要求 agent 建立文件式项目操作系统（AGENTS.md、plan.md、tasks.md、knowledge.md、FAILURE.md）
- 按 BUILD ORDER 依次搭建控制面、workers、记忆、模型路由、审批预算与 eval harness
- 以闭环验证为首个里程碑：目标→任务图→执行→验证→记忆更新→人工可见
- 附 curl 终端命令一键复制提示词到剪贴板

## 适用场景

- 让 Claude Code/Cursor 等编码 agent 搭建可持续跨会话工作的 agent 系统
- 为长期多阶段项目建立带验证与记忆的 agent 工作流
- 用附带的 CSV 等小任务先验证 agent 是否遵循提示词

## 场景标签

`提示工程` `编码 Agent` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: A copy-paste system prompt for people who use coding agents like Claude Code, Codex, or Cursor: paste it in, and you
> L13: Left alone, most agent sessions forget everything between runs, call work done without checking it, and stall once 

## 星数曲线

```mermaid
xychart-beta
    title "fainir/most-capable-agent-system-prompt 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 888 --> 901
    line [890, 889, 890, 891, 893, 895, 896, 898, 900, 900]
```

2026-11-18 890 → 2026-12-17 900（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ccfadcf1cf1e` · [字段定义](../../DATASET.md)*
