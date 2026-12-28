# cold-atom/Orca

⭐ 95 · GDScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/cold-atom/Orca) · [官网](https://aiorca.dev) · 个人维护

**Godot 编辑器内置的安全优先 AI 开发 agent 插件**

以 Godot EditorPlugin 形式运行在编辑器内的 AI agent，可检查活动场景、节点、脚本、项目设置与依赖，提出修改提案并在 Apply/Reject 审核后应用；Plan 模式只读，Work 模式默认需审核，项目访问限定在 res:// 内，运行时验证有边界。接入方式支持 Orca Cloud、自带 API key 或通过 Ollama/LM Studio 等 OpenAI 兼容服务器使用本地模型，兼容 Godot 4.7.2/4.8，通过 GitHub Releases 归档安装。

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

- Plan/Work 双模式，提案经 Apply/Reject 审核并校验后应用
- 项目访问限定 res://，未保存文件受保护，工具调用有边界
- 支持 Ollama、LM Studio 及任意 OpenAI 兼容本地服务器
- 1.13.0 加入带审核的文件操作与资产工作流，删除带恢复副本

## 适用场景

- 在 Godot 编辑器内用 AI 检查项目并提出经过审核的场景/脚本修改
- 通过本地模型（Ollama/LM Studio）在不使用云端 API 的情况下运行 agent
- 多步骤开发工作用 checklist 与历史对话管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Orca is an MIT-licensed AI agent built directly into the Godot editor. It combines project exploration, editor awar
> L28: Connect an **Orca Cloud account**, bring your own provider API key, or use a local model through **Ollama**, **LM S

## 星数曲线

```mermaid
xychart-beta
    title "cold-atom/Orca 星数(近 17 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 56 --> 98
    line [59, 60, 62, 64, 70, 71, 72, 73, 74, 75, 83, 85, 86, 91, 92, 95, 95]
```

2026-11-29 59 → 2026-12-28 95（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ca3f6e2e7188` · [字段定义](../../DATASET.md)*
