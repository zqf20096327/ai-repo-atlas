# cold-atom/Orca

⭐ 83 · GDScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/cold-atom/Orca) · [官网](https://aiorca.dev) · 组织维护

**嵌入 Godot 编辑器的 AI 开发 Agent，安全地检查与修改项目**

以 Godot EditorPlugin 形式运行在编辑器内的 AI agent，提供项目探查（场景、节点、脚本、设置、依赖、诊断）、编辑器上下文感知与 Godot 专用工具。工作流分只读 Plan 模式与默认需 Apply/Reject 审核的 Work 模式，变更前做校验与过期文件检查，支持带检查点的自动应用与受控撤销。可在限定进程中运行场景并读取诊断，项目访问限制在 res:// 内。接入方式包括 Orca Cloud、自有 API key 或本地模型服务器，Godot 4.7.2 通过 GitHub Releases 存档安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Plan 只读/Work 审核两阶段工作流，变更可校验、可回退
- 内置 Godot 场景、脚本、资源与诊断探查能力
- 支持 Ollama、LM Studio 等 OpenAI 兼容本地模型服务器
- 项目访问限定 res://，工具调用与游戏进程均有边界

## 适用场景

- 在 Godot 编辑器内让 AI 提议并审核代码/场景修改
- 让 agent 检查场景结构与资源依赖后执行多步骤任务
- 用本地模型以无 API key 方式驱动编辑器内 AI 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Orca is an MIT-licensed AI agent built directly into the Godot editor. It combines project exploration, editor awar
> L46: - **Plan mode** is read-only. **Work mode** defaults to reviewed changes with Apply and Reject decisions.

## 星数曲线

```mermaid
xychart-beta
    title "cold-atom/Orca 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 41 --> 78
    line [44, 45, 46, 48, 49, 50, 51, 55, 57, 59, 60, 62, 64, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-18 44 → 2026-12-17 75（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3e9ff62dbd51` · [字段定义](../../DATASET.md)*
