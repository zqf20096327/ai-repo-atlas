# QwenLM/Qwen-Live-Delivery-Plugin

⭐ 61 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/QwenLM/Qwen-Live-Delivery-Plugin) · 组织维护 · 中文 README

**面向 Codex/Qwen/Claude 等 CLI Agent 的边交付边纠偏插件**

为长时程 Agent 任务提供的交付控制插件：Agent 持续产出可用的最小版本并逐版迭代，用户通过本地浏览器工作台随时预览版本、追加需求、调整时间预算或停止任务（human-in-the-loop）。包含引导技能（$ld:go）、管理交付计划与版本快照的 MCP 工具（ld_begin/ld_publish/ld_status/ld_done），以及把用户反馈注入上下文、阻止提前收尾的生命周期 Hooks。发布版免 npm install，面向 Linux/macOS 与 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三大模块：Live Delivery Skill、MCP 交付工具、生命周期 Hooks
- 本地浏览器工作台预览/下载版本并注入新需求
- 保留完整版本快照，停止或预算耗尽后已交付版本仍可查看
- 支持 Codex CLI，并为 Qwen Code / Claude Code 提供 CLI 启动任务方式

## 适用场景

- 把耗时的开发任务交给 Agent，中途调整方向而不失控
- 长任务运行中持续试用每个交付版本并追加需求
- 设定时间预算让 Agent 自动收尾并保留全部交付记录

## 场景标签

 · 领域:LLM 基础设施/Agent 工具

## 证据(README 行号)

> L11: As long-horizon AI agents become increasingly mainstream, a very real concern remains: have you ever felt uneasy ha
> L69: From the repository root, run `qwen extensions link "$PWD/live-delivery"` and confirm the install. Start a new `qwe

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/Qwen-Live-Delivery-Plugin 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-22", "2026-12-25"]
    y-axis "stars" 50 --> 62
    line [51, 52, 53, 54, 56, 58, 59, 60, 61, 61]
```

2026-11-26 51 → 2026-12-25 61（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `24795306d4d6` · [字段定义](../../DATASET.md)*
