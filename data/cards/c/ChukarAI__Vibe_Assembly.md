# ChukarAI/Vibe_Assembly

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/ChukarAI/Vibe_Assembly) · [官网](https://github.com/ChukarAI/Vibe_Assembly/releases/tag/v2.8.0) · 组织维护

**给小型专注 agent 的多智能体编码执行框架，避免单聊天上下文耗尽**

纯 Rust 编写的多智能体编码 harness：小而专注的角色通过受监管的 .ai/ 状态契约通信，每次编辑经过哈希锚定补丁、检查+测试门、恢复栈与结构化停止原因的确定性执行流程。提供两个二进制：面向人的桌面 GUI（Windows）与 CLI，以及 MCP-first 的 vibe-assembly-agent 供其他 agent 驱动，同一版本号发布。含 Vibe Router 与 Vibe Local 本地推理端点、runs diff 与 doctor 探针；Computer Use 默认 dry-run，实时 OS 输入需逐会话显式启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hash-anchored 补丁与 check+test 门构成的确定性执行 harness
- MCP-first agent 二进制与其他 agent 互操作，人类 GUI/CLI 共享同一版本
- 模型感知任务分级与 Boss/coder 分离的订阅 token 节省计量
- Computer Use 默认 dry-run，实时输入需显式启用加应用白名单

## 适用场景

- 让多个小型 agent 协作维护大型软件项目
- 通过 MCP 让其他 agent 驱动编码任务执行
- 统计并估算多 agent 编码相对单 Boss 模式的 token 节省

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Vibe Assembly lets small, focused agents build and maintain large software
> L16: **Which binary.** Agents drive `vibe-assembly-agent` (the MCP server +
> L47: Use focused roles that communicate through regulated markdown state in `.ai/`,

## 星数曲线

```mermaid
xychart-beta
    title "ChukarAI/Vibe_Assembly 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-14", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 12, 13, 13]
```

2026-12-01 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `0f83fc32dfa9` · [字段定义](../../DATASET.md)*
