# cold-atom/Orca

⭐ 91 · GDScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/cold-atom/Orca) · [官网](https://aiorca.dev) · 组织维护

**Godot 编辑器内置 AI 开发 agent：审查式代码变更**

以 Godot EditorPlugin 形式运行的 AI 开发 agent，可在编辑器内检查活动场景、节点、脚本、项目设置与依赖，提出 Godot 感知的修改建议并经 Apply/Reject 审查后应用。提供只读 Plan 模式与默认需审查的 Work 模式，变更经权限、路径、冲突与验证检查，限制在 res:// 范围内。接入方式包括 Orca Cloud、自带 API key 的云厂商，或通过 Ollama/LM Studio 等 OpenAI 兼容本地服务器。要求 Godot 4.7.2 或 4.8，通过 GitHub Releases 下载后放入 addons 目录启用。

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

- Plan 只读模式与 Work 审查模式分离，变更可回滚
- 支持 Ollama/LM Studio 等本地模型与多家云 provider
- 项目访问限制在 res://，保护符号链接与自身插件目录
- 有界运行时流程：运行保存场景并捕获诊断

## 适用场景

- 在 Godot 编辑器内让 AI 提出并审查场景/脚本修改
- 通过本地模型在离线环境下使用 AI 辅助开发
- 对 Godot 项目做只读探索与结构、动画、API 检查

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Orca is an MIT-licensed AI agent built directly into the Godot editor. It combines project exploration, editor awar
> L41: Orca runs as a Godot `EditorPlugin` inside the editor. It can inspect the active scene, selected nodes, scripts, pr
> L79: - Orca Cloud (managed account access)

## 星数曲线

```mermaid
xychart-beta
    title "cold-atom/Orca 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 46 --> 95
    line [50, 51, 55, 57, 59, 60, 62, 64, 70, 71, 72, 73, 74, 75, 83, 85, 86, 91, 91]
```

2026-11-24 50 → 2026-12-23 91（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6a7ca63af18e` · [字段定义](../../DATASET.md)*
