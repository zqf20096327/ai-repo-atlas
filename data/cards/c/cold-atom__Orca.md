# cold-atom/Orca

⭐ 91 · GDScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/cold-atom/Orca) · [官网](https://aiorca.dev) · 组织维护

**内置于 Godot 编辑器的安全优先 AI 编码代理**

以 Godot EditorPlugin 形式运行的 AI 开发代理，结合项目探索、编辑器状态感知与 Godot 专用工具，通过 Plan（只读）到 Work（受审变更）的工作流提出并验证改动；每项变更需 Apply/Reject 审核并经路径、冲突与校验检查，运行时操作限制在受控进程内。接入方式支持 Orca Cloud 账号、自带 API key 或经 Ollama/LM Studio 等 OpenAI 兼容本地服务器使用本地模型，面向使用 Godot 4.7.2/4.8 的开发者。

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

- Plan 只读/Work 受审的双模式工作流，变更可回滚并带检查点
- 通过 Ollama、LM Studio 或任意 OpenAI 兼容服务器接入本地模型
- 作为 EditorPlugin 感知场景、节点、脚本、项目设置与诊断
- 项目访问限定 res:// 并保护符号链接与自身插件目录

## 适用场景

- 在 Godot 编辑器内让 AI 检查项目并提交可审核的代码改动
- 用本地模型在离线环境下进行 Godot 脚本与场景修改
- 多步骤任务中浏览历史对话并维护检查清单

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Orca is an MIT-licensed AI agent built directly into the Godot editor. It combines project exploration, editor awar
> L28: Connect an **Orca Cloud account**, bring your own provider API key, or use a local model through **Ollama**, **LM S

## 星数曲线

```mermaid
xychart-beta
    title "cold-atom/Orca 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 46 --> 95
    line [50, 51, 55, 57, 59, 60, 62, 64, 70, 71, 72, 73, 74, 75, 83, 85, 86, 91, 91]
```

2026-11-23 50 → 2026-12-22 91（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `6290e93474ca` · [字段定义](../../DATASET.md)*
