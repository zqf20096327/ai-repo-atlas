# godot-fun/gai

⭐ 249 · GDScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/godot-fun/gai) · 个人维护

**基于 Godot 引擎构建的桌面 AI 编程 agent**

以 Godot 场景实现的桌面编程 agent：读取代码库、规划、编辑文件、运行命令与测试、展示 diff，并通过 git 回滚工作区；每轮对话作为检查点可还原单个文件或整体回退。后台 agent 在压缩期间维护 .memory/ 目录的 Markdown 记忆；内置 40 个技能（含音频、图像、视频、TTS 脚本）、MCP 网关接入外部工具、本地 llama.cpp 服务读取图像。运行于隔离的 .dependency/ 目录，仅支持 Windows 10/11，需安装 Git。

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

- agent 循环：读代码、计划、编辑、跑测试、diff 与 git 回滚
- .memory/ 纯 Markdown 持久记忆，由后台 agent 在压缩时整理
- 40 个技能（36 个带脚本）与 MCP 工具接入同一对话流
- Qwen3.8-27B 经 llama.cpp 本地推理，数据不出本机

## 适用场景

- 让 agent 端到端完成代码修改、测试与回滚
- 纯本地部署，代码与截图不离开本机
- 复用 zfoo/ Godot 框架开发自己的 Godot 项目
- 通过技能库处理音频、图像、视频等资产

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An AI coding agent built in Godot.
> L13: > **Built on a game engine** — the entire app is a Godot scene: GPU-drawn UI, shader effects, and visuals that reac
> L53: - 🧠 **An agent loop, not autocomplete.** Reads the codebase, plans, edits, runs commands and tests, then keeps goin

## 星数曲线

```mermaid
xychart-beta
    title "godot-fun/gai 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 188 --> 254
    line [193, 202, 203, 204, 205, 206, 207, 210, 216, 226, 233, 237, 238, 239, 240, 242, 243, 244, 245, 246, 248, 249, 249]
```

2026-11-07 193 → 2026-12-07 249（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4d498b1b4b72` · [字段定义](../../DATASET.md)*
