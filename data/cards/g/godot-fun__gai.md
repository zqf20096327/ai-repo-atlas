# godot-fun/gai

⭐ 243 · GDScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/godot-fun/gai) · 个人维护

**基于 Godot 引擎构建的桌面 AI 编码 agent**

以 Godot 场景实现整个应用的桌面编码 agent：读取代码、检索、编辑、运行测试、展示 diff，并可用 git 回滚；每轮对话生成检查点，可单文件恢复或整工作区回滚。带 .memory/ 目录的持久记忆（后台 agent 在压缩时整理）、MCP 接入、36 个资产技能（音频/图像/视频/TTS）、浏览器操作服务与本地 llama.cpp 推理（Qwen3.8-27B 读图与对话，数据不出本机）。依赖 Windows 10/11 与 Git，依赖项统一落在 .dependency/ 目录。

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

- agent 循环：探索、编辑、运行命令与测试直至任务完成
- 每轮对话为检查点，支持单文件恢复与工作区整体回滚
- 本地部署：GGUF 模型经 llama.cpp 在 127.0.0.1 运行
- 36 个资产技能与 MCP 工具接入同一会话

## 适用场景

- 在 Windows 桌面上用 agent 自动完成代码修改与测试验证
- 需要本地推理、代码不上传的开发环境
- 通过 MCP 与资产技能扩展编码之外的音视频处理流程

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI coding agent built in Godot.
> L13: > **Built on a game engine** — the entire app is a Godot scene: GPU-drawn UI, shader effects, and visuals that reac
> L53: - 🧠 **An agent loop, not autocomplete.** Reads the codebase, plans, edits, runs commands and tests, then keeps goin

## 星数曲线

```mermaid
xychart-beta
    title "godot-fun/gai 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 188 --> 248
    line [195, 196, 197, 198, 199, 193, 202, 203, 204, 205, 206, 207, 210, 216, 226, 233, 237, 238, 239, 240, 242, 243, 243]
```

2026-10-27 195 → 2026-11-29 243（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `379286a42fcb` · [字段定义](../../DATASET.md)*
