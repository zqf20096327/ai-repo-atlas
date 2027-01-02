# cold-atom/Orca

⭐ 102 · GDScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cold-atom/Orca) · [官网](https://aiorca.dev) · 组织维护 · 中文 README

**内置 Godot 编辑器的 AI 编码 agent 插件**

以 Godot EditorPlugin 形式运行在编辑器内的 AI agent，可读取活动场景、节点、脚本、项目设置与诊断信息，按 Plan（只读）/Work（需审阅 Apply/Reject）两阶段提出 Godot 相关改动，改动前经过路径、冲突与验证检查，可回滚。接入方式支持 Orca Cloud、自备 API key 或 Ollama/LM Studio 等本地 OpenAI 兼容服务器；可选 Python 分析 worker 可检视未知文件。要求 Godot 4.7.2 或 4.8，通过 GitHub Releases 下载归档安装。MIT 许可。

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

- Plan 只读 / Work 审阅变更的两阶段工作流，变更可回滚
- 以 EditorPlugin 形式感知场景、节点、脚本与编辑器状态
- 支持 Ollama、LM Studio 及任意 OpenAI 兼容本地服务器，本地模式可免 API key
- Agent 可结合短 Python 程序分析未知文件，需逐次审批运行

## 适用场景

- 在 Godot 编辑器内用 AI 检查并修改场景与 GDScript
- 本地模型环境下做不外发代码的 AI 辅助开发
- 需要每处改动都人工审阅的受控 agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Orca is an MIT-licensed AI agent built directly into the Godot editor. It combines project exploration, editor awar
> L104: Orca can connect to local models served by **Ollama**, **LM Studio**, or another OpenAI-compatible server. Start t
> L73: 3. Open the project in **Godot 4.7.2 or 4.8** and enable **Orca** in **Project > Project Settings > Plugins**.

## 星数曲线

```mermaid
xychart-beta
    title "cold-atom/Orca 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 61 --> 104
    line [64, 70, 71, 72, 73, 74, 75, 83, 85, 86, 91, 92, 95, 98, 101, 101]
```

2026-12-04 64 → 2027-01-02 101（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `84d3a90b5188` · [字段定义](../../DATASET.md)*
