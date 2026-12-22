# DotHarness/dotcraft-unity

⭐ 24 · C# · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/DotHarness/dotcraft-unity) · 组织维护 · 中文 README

**让 AI agent 操控 Unity Editor 的集成与自动化工具**

为 Unity Editor 提供 AI agent 集成层：agent 可在运行中的 Unity Editor 里执行 C#、编译脚本并读取编译错误、跟踪 Play Mode 与域重载状态，且无需向项目安装任何内容。支持 Unity 2021 至 Unity 7 Alpha（Windows x64）。安装路径覆盖 DotCraft 插件市场、Codex marketplace，以及其他 agent 通过复制 Skills 目录加 PowerShell 脚本安装 CLI；编辑器内聊天需另装 Unity ACP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 可在运行中的 Editor 执行 C# 并读取编译错误
- 跟踪 Play Mode 与 reload 状态，无需向项目安装内容
- 支持 DotCraft、Codex 插件市场及其他 agent 的 Skills 接入
- 支持 Unity 2021 至 Unity 7 Alpha（Windows x64）

## 适用场景

- 让 agent 检查场景并列出缺失脚本的 GameObject
- 在 Editor 内编译脚本并自动读取报错
- 自动化跟踪 Unity 的 Play Mode 与域重载

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Unified AI agent integration and automation for Unity Editor.
> L9: Your agent can run C# in a running Unity Editor, compile scripts and read the errors, and keep track of play mode an

## 星数曲线

```mermaid
xychart-beta
    title "DotHarness/dotcraft-unity 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-10", "2026-12-22"]
    y-axis "stars" 22 --> 25
    line [24, 23, 24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d329f872764a` · [字段定义](../../DATASET.md)*
