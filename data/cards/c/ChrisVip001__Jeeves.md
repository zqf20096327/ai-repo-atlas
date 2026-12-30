# ChrisVip001/Jeeves

⭐ 96 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**本地优先的 Rust agent 工作台：编码、提醒与交接验证**

基于 Rust 引擎构建的本地 agent 工作台，含三类能力：Workbench 编码工作区（运行命令、展示 diff 与测试结果）、Commitments 延后跟进提醒（本地服务定时检查、重启后补齐）、Handoff 模拟器（以回执确认交接，物理操作保持禁用）。内核统一处理审批、回执与验证，同一本地历史可在终端、浏览器或桌面应用中续用。0.2.0 为源码发布，桌面应用需本地以 Node.js 与 npm 构建。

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

- Rust 引擎的本地 agent 工作台，含终端/浏览器/桌面三种界面
- 内核统一处理审批、回执与结果验证，环境定义可用动作
- 延后跟进：设定时间复查文件，本地服务运行时检查、重启后补齐
- macOS 提供隔离会话选项，可要求每组模型命令逐一确认

## 适用场景

- 在本地工作区让模型改代码并审阅 diff 与测试结果
- 设置延后检查任务，由本地服务定时执行并通知
- 在另一应用中使用桌面控制并由快捷键随时接管

## 场景标签

`Agent 框架` `AI 助手` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Jeeves is a local agent workbench built on a Rust engine.** Watch commands run, review the patch beside the conver
> L43: See the local guide for desktop prerequisites, ChatGPT, Copilot, Vertex AI, API keys, model selection, skills, MCP 

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-25", "2026-12-30"]
    y-axis "stars" 95 --> 114
    line [111, 112, 113, 112, 96, 96]
```

2026-12-01 111 → 2026-12-30 96（-15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `96078a388ada` · [字段定义](../../DATASET.md)*
