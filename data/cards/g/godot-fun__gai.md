# godot-fun/gai

⭐ 245 · GDScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/godot-fun/gai) · 个人维护

**面向开发者的基于 Godot 引擎的 AI 编程 Agent 桌面应用**

以 Godot 场景构建的桌面 AI 编程 Agent：读写代码、执行命令与测试、展示 diff，并可通过 Git 检查点回滚工作区。内置 40 个技能（含音频、图像、视频、TTS 脚本）、MCP 接入、浏览器操作服务与本地 GGUF 模型推理，可完全本地部署（指向 127.0.0.1）。附带的 zfoo/ 框架可复用于任意 Godot 4.6 项目，并提供与 OpenCode、Cursor、Claude 等其他 Agent 的技能与指令互通方式。仅支持 Windows 10/11，需 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 Agent 循环：读代码、检索、编辑、运行测试、diff 与回滚检查点
- 本地部署：llama.cpp 运行 Qwen3.8-27B，图像读取与对话不出本机
- 40 个技能库（36 个带脚本）+ MCP 网关与浏览器操作（Playwright）
- 可复用的 zfoo/ GDScript 框架（聊天/网络/UI/音频/热更新等模块）

## 适用场景

- 让 Agent 在本地完成代码编辑、测试与回滚的完整任务
- 离线环境下进行图像理解与文本对话的编程辅助
- 在 Godot 项目中复用 zfoo 框架构建自己的工具
- 将技能目录共享给 Cursor/Claude 等其他编码 Agent

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: > **Built on a game engine** — the entire app is a Godot scene: GPU-drawn UI, shader effects, and visuals that reac
> L17: > **Local deployment** — the engine, runtimes, and GGUF models land in `.dependency/`; point chat at `127.0.0.1` an
> L53: - 🧠 **An agent loop, not autocomplete.** Reads the codebase, plans, edits, runs commands and tests, then keeps goin

## 星数曲线

```mermaid
xychart-beta
    title "godot-fun/gai 星数(近 23 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 188 --> 250
    line [197, 198, 199, 193, 202, 203, 204, 205, 206, 207, 210, 216, 226, 233, 237, 238, 239, 240, 242, 243, 244, 245, 245]
```

2026-10-31 197 → 2026-12-03 245（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `a7d1069bfb27` · [字段定义](../../DATASET.md)*
