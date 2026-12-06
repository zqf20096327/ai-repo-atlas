# cold-atom/Orca

⭐ 70 · GDScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/cold-atom/Orca) · [官网](https://aiorca.dev) · 个人维护

**面向 Godot 开发者的 AI 编码 agent 编辑器插件，受控改代码**

以 Godot EditorPlugin 形式内嵌于编辑器的 AI 开发 agent：可检查活动场景、节点、脚本、项目设置与依赖，提出 Godot 感知的修改并在应用前验证。工作流分只读 Plan 模式与默认逐条审阅的 Work 模式，修改前检查过期/未保存文件，可回滚；运行游戏在受限的 Orca 自有进程内完成。接入方式支持 Orca Cloud、自带 API key 或本地 OpenAI 兼容服务器；项目访问限制在 res:// 内，需 Godot 4.7.2。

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

- Plan（只读）/Work（审阅后应用）双模式，变更可回滚
- 支持 Ollama/LM Studio 等本地 OpenAI 兼容服务器，无需 API key
- 项目访问限定 res://，保护符号链接与自身插件目录
- 受限的 Orca 自有进程运行场景并捕获诊断

## 适用场景

- 在 Godot 编辑器内让 AI 提出并审阅场景/脚本修改
- 用本地模型在不暴露 API key 的情况下驱动编码 agent
- 多步骤任务中维护检查清单并回看项目对话历史

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Orca is an MIT-licensed AI agent built directly into the Godot editor. It combines project exploration, editor awar
> L40: - **Plan mode** is read-only. **Work mode** defaults to reviewed changes with Apply and Reject decisions.

## 星数曲线

```mermaid
xychart-beta
    title "cold-atom/Orca 星数(近 22 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 7 --> 75
    line [12, 30, 35, 37, 40, 41, 42, 44, 45, 46, 48, 49, 50, 51, 55, 57, 59, 60, 62, 64, 70, 70]
```

2026-11-06 12 → 2026-12-06 70（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `27550adfddb3` · [字段定义](../../DATASET.md)*
