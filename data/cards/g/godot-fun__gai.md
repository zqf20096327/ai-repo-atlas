# godot-fun/gai

⭐ 250 · GDScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/godot-fun/gai) · 个人维护

**基于 Godot 引擎构建的桌面 AI 编码代理**

以 Godot 场景实现的桌面编码代理：读取代码库、规划、编辑、运行命令与测试，并在任务未完成时继续执行；每轮对话作为检查点，可对比 diff、还原单文件或回滚工作区。后台代理在压缩期间整理 `.memory/` Markdown 记忆文件，内置 40 个技能（36 个带脚本）覆盖音频、图像、视频、TTS 等资产处理，支持 MCP 服务器接入与 OpenCode/Codex/Cursor/Claude 等其他代理协作。本地部署时模型运行时与 GGUF 模型落在 `.dependency/`，聊天指向 127.0.0.1。需 Windows 10/11 与 Git。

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

- 完整的代理循环：探索、搜索、编辑、验证、复查，配合检查点与 Git 回滚
- 后台代理整理 `.memory/` 纯 Markdown 持久记忆，可检查、编辑、删除
- 40 个技能库（36 个带脚本）覆盖音频/图像/视频/TTS，另有 MCP 网关接入外部工具
- 本地部署：llama.cpp 运行 Qwen3.8-27B，本机读取图像与文本聊天

## 适用场景

- 让代理自主完成代码修改并运行测试验证
- 在本地离线环境下运行编码代理，数据不出本机
- 复用 zfoo GDScript 框架构建自己的 Godot 项目
- 通过技能库处理音频、图像、视频等开发资产

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI coding agent built in Godot.
> L53: - 🧠 **An agent loop, not autocomplete.** Reads the codebase, plans, edits, runs commands and tests, then keeps goin
> L17: > **Local deployment** — the engine, runtimes, and GGUF models land in `.dependency/`; point chat at `127.0.0.1` an

## 星数曲线

```mermaid
xychart-beta
    title "godot-fun/gai 星数(近 19 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 203 --> 254
    line [207, 210, 216, 226, 233, 237, 238, 239, 240, 242, 243, 244, 245, 246, 248, 249, 248, 249, 250]
```

2026-11-14 207 → 2026-12-13 250（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c14f2484e703` · [字段定义](../../DATASET.md)*
