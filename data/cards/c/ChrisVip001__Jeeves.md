# ChrisVip001/Jeeves

⭐ 96 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**Rust 引擎驱动的本地 agent 工作台：运行、审批与验证**

基于 Rust 引擎的本地 agent 工作台，同一内核提供三种结果核验方式：Workbench 编码工作区（执行命令、生成 diff、运行测试并捕获变更）、Commitments 定时跟进提醒、Handoff 模拟器（用回执确认交接）。支持浏览器、终端 UI 与 Electron 桌面端三种入口，会话历史保存在本地；宿主决定命令能否执行并留存证据，可要求每组模型命令确认。0.2.0 为源码发布，桌面端需本地构建。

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

- 一套内核承载 Workbench/Commitments/Handoff 三种核验能力
- 命令执行、diff 审查、测试运行与定时跟进在同一工作流
- 浏览器/终端/Electron 桌面端共享同一本地历史
- 提供可复现的已发布评测报告

## 适用场景

- 在本地隔离会话中让模型改代码并审查 diff 与测试结果
- 设置稍后核查文件的任务并在本地收件箱跟踪结果
- 离线/本地优先环境下管理 agent 会话历史

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Jeeves is a local agent workbench built on a Rust engine.** Watch commands run, review the patch beside the conver
> L43: See the local guide for desktop prerequisites, ChatGPT, Copilot, Vertex AI, API keys, model selection, skills, MCP 

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-25"]
    y-axis "stars" 61 --> 117
    line [65, 102, 111, 112, 113, 112, 96]
```

2026-11-26 65 → 2026-12-25 96（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6039bb2366a5` · [字段定义](../../DATASET.md)*
