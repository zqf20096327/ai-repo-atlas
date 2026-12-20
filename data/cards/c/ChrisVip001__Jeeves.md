# ChrisVip001/Jeeves

⭐ 112 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ChrisVip001/Jeeves) · [官网](https://github.com/ChrisVip001/Jeeves/releases) · 个人维护 · 中文 README

**本地运行的 Rust agent 引擎：带编码工作区与审批验证内核**

用 Rust 实现的 agent 引擎，核心是一个可接受模型与环境、协调多次调用并留存证据（审批、回执、验证）的内核。基于该内核提供三种形态：General 编码工作区（运行命令、执行测试、查看 diff，支持终端 UI、浏览器与 Electron 桌面端，本地保存会话历史）、Personal 单用户 CLI 提醒、Robot-use 模拟器。无 API key 可运行最小示例；正式使用需自行配置模型连接，费用由 provider 收取。源码发布，需 Rust 1.100+ 构建，桌面端需 Node.js 22.12+。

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

- 一个内核驱动三种 agent：General 编码、Personal 提醒、Robot-use 模拟
- General 支持终端 UI、浏览器与 Electron 桌面端，同一本地历史续接
- 内核匹配每次调用结果并留存回执/证据（approvals、receipts、verification）
- 无需 API key 即可运行最小示例（cargo run）

## 适用场景

- 让 AI 以本地工作区形式完成项目修改并审查 diff
- 本地隐私优先地运行个人提醒类 agent
- 为自研 agent 嵌入带验证与回执的执行循环

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **A Rust agent engine with a coding workspace you can run locally.** Give General a task, watch the commands run, an
> L56: The kernel accepts a model and an environment. An environment offers zero or one action. A model can request severa
> L30: > General runs Bash with **your account's permissions**, without a sandbox or per-command approval. A working direc

## 星数曲线

```mermaid
xychart-beta
    title "ChrisVip001/Jeeves 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-20"]
    y-axis "stars" 45 --> 119
    line [94, 51, 53, 59, 65, 102, 111, 112, 113, 112, 112]
```

2026-11-21 94 → 2026-12-20 112（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `82b3148f3fc9` · [字段定义](../../DATASET.md)*
