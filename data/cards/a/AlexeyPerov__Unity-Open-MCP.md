# AlexeyPerov/Unity-Open-MCP

⭐ 22 · C# · MIT · 推送 2026-12-21 · [GitHub](https://github.com/AlexeyPerov/Unity-Open-MCP) · 个人维护

**让 AI agent 操控 Unity 的 MCP 工具集**

面向 Unity 项目的 MCP 实现工具集，提供 270+ 带类型工具，充当 AI agent（Claude Code、Cursor 等）与 Unity 编辑器之间的桥梁：编辑 GameObject、场景、prefab、材质与包域，变更走 checkpoint→mutate→validate 流程；agent 可在运行中的游戏上模拟点击、输入、手势做 playtest 并生成 Markdown 报告，发现的问题可保存为无需模型即可回放的场景文件。支持在线、headless 与离线三种执行方式，需要 Unity 2022.3 LTS+ 与 Node.js 18+。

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

- 270+ 带类型工具，带安全门控的变更流程（checkpoint→mutate→validate）
- agent 模拟测试者操控运行中的游戏并产出可回放的场景文件与报告
- 支持 live、headless、offline 执行与 CI/CLI 流程
- 一条命令完成包 pin、MCP 配置与 agent skill 安装

## 适用场景

- 让 AI agent 帮我自动化编辑 Unity 场景与 prefab
- 对游戏做自动化回归测试并生成审查报告
- 在 CI 中加入基于 agent 的健康检查与回归门控

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: Unity Open MCP is one of the broadest open-source MCP implementations for Unity,
> L12: with **270+ typed tools** in a production-oriented automation stack. Safety-gated

## 星数曲线

```mermaid
xychart-beta
    title "AlexeyPerov/Unity-Open-MCP 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 21, 22, 22]
```

2026-11-25 20 → 2026-12-24 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `749ca397805d` · [字段定义](../../DATASET.md)*
