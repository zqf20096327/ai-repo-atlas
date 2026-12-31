# alexwkleung/reika

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/alexwkleung/reika) · [官网](https://reikacode.com) · 个人维护

**面向本地小模型的编码 agent CLI**

Reika 是一个可在终端运行的编码 agent CLI，通过 OpenAI 兼容端点连接本地或托管模型（重点适配 8B–35B、Q2–Q4 量化的本地小模型）。核心机制包括：旧工具输出折叠为单行摘要的上下文管理、重复读取与推理失控的循环打断、对模型编辑的类型检查与计划进度跟踪，以及 agent/plan/grind/minimal/chat 等 7 种模式切换。安全方面默认对危险命令弹窗确认，macOS 上以内核沙箱运行 shell 命令，无遥测。README 说明其处于 pre-1.0 阶段，命令与行为可能在版本间变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 面向 8B–35B 本地量化模型的上下文管理与循环打断机制
- 7 种模式（agent/plan/minimal/vibe/grind/chat/shell）按 Shift+Tab 或斜杠命令切换
- 危险命令默认确认，macOS 内核沙箱限制 shell 写入与网络
- 支持 stdio MCP 服务器扩展工具，Markdown 技能转为斜杠命令

## 适用场景

- 在本地 GPU 上用小模型完成多文件代码修改任务
- 对代码改动做类型检查与计划进度跟踪的 agent 会话
- 无遥测环境下让模型编辑只在本机沙箱内执行 shell 命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A coding agent CLI for local and hosted models,
> L16: Reika is a coding agent CLI for local and hosted models. It was designed around small local models first (8B–35B, o

## 星数曲线

```mermaid
xychart-beta
    title "alexwkleung/reika 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-02 18 → 2026-12-31 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7acf6dd8426d` · [字段定义](../../DATASET.md)*
