# ChrisVip001/Jeeves

⭐ 112 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**本地优先的 Rust agent 工作台：编码、提醒与模拟一个内核**

基于 Rust 引擎的本地 agent 工作台，含三个能力面：Workbench 编码工作区（模型发出 bash 命令、捕获 diff、运行测试）、Commitments 后续跟进（定时提醒写入本地收件箱）、Handoff 模拟器（回执验证但禁用物理操作）。内核统一处理审批、回执与验证，主机决定可执行内容并保留证据。提供浏览器 UI、终端 TUI、CLI 脚本模式与需本地构建的 Electron 桌面端；历史与跟进数据保存在本地。0.2.0 仅源码发布，需 Rust 与 Node.js 构建。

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

- 一个内核承载编码工作台、定时跟进与交接模拟三种验证方式
- 本地运行时检查跟进任务，重启后补齐错过的结果
- 支持浏览器、终端 UI、CLI 脚本（--json）与桌面应用多种入口
- macOS 提供受限的 Isolated shell 会话选项

## 适用场景

- 在本地工作区让模型改代码并审查 diff 与测试结果
- 设置定时复查任务，稍后在本地收件箱查看结果
- 用脚本模式以 JSON 输出批量运行 agent 任务

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Jeeves is a local agent workbench built on a Rust engine.** Watch commands run, review the patch beside the conver
> L29: 1. Open **Settings → Models → Add connection**. Choose a provider and confirm which connection new conversations us
> L49: The kernel accepts a model and an environment. An environment offers zero or one action. A model can request severa

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-24"]
    y-axis "stars" 54 --> 118
    line [59, 65, 102, 111, 112, 113, 112, 112]
```

2026-11-25 59 → 2026-12-24 112（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `daf8c36ec181` · [字段定义](../../DATASET.md)*
