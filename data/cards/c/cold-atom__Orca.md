# cold-atom/Orca

⭐ 71 · GDScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/cold-atom/Orca) · [官网](https://aiorca.dev) · 组织维护

**嵌入 Godot 编辑器的安全优先 AI 开发 Agent 插件**

以 Godot EditorPlugin 形式运行在编辑器内的 AI 编码 Agent：可读取活动场景、节点、脚本、项目设置与依赖诊断，生成 Godot 感知的修改提案；Plan 模式只读，Work 模式默认逐项 Apply/Reject 审核后才写入，应用前校验过期或未保存文件，支持带检查点的 Auto apply 与有界运行时验证。接入方式包括 Orca Cloud、自备 API key 或 Ollama/LM Studio 等本地 OpenAI 兼容服务器。仅面向 Godot 4.7.2 项目，不定位为通用聊天机器人。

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

- Plan 只读 / Work 审核写入的两阶段工作流，变更可回退
- 项目访问限定在 res:// 内，保护符号链接与自身插件目录
- 支持 Orca Cloud、多家托管 Provider 及 Ollama/LM Studio 本地模型
- 有界的 Orca 自有游戏进程运行与诊断捕获

## 适用场景

- 在 Godot 编辑器内让 AI 提出并经审核后修改场景与脚本
- 接入本地 Ollama/LM Studio 模型做离线开发辅助
- 需要逐项审批 AI 代码改动、防止误写未保存文件的工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Orca is an MIT-licensed AI agent built directly into the Godot editor. It combines project exploration, editor awar
> L46: - **Plan mode** is read-only. **Work mode** defaults to reviewed changes with Apply and Reject decisions.
> L97: Orca can connect to local models served by **Ollama**, **LM Studio**, or another OpenAI-compatible server. Start th

## 星数曲线

```mermaid
xychart-beta
    title "cold-atom/Orca 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 26 --> 75
    line [30, 35, 37, 40, 41, 42, 44, 45, 46, 48, 49, 50, 51, 55, 57, 59, 60, 62, 64, 70, 71, 71]
```

2026-11-08 30 → 2026-12-08 71（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fea7482ab077` · [字段定义](../../DATASET.md)*
