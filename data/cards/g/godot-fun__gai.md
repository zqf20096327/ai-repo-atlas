# godot-fun/gai

⭐ 250 · GDScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/godot-fun/gai) · 个人维护

**用 Godot 引擎构建的桌面 AI 编码代理**

整个应用是一个 Godot 场景：代理循环读取代码库、规划、编辑、运行测试并展示 diff，可按检查点回滚（依赖 Git）。内置 40 个技能（36 个带脚本，覆盖音频/图像/视频/TTS 等资产处理）、MCP 工具接入、以纯 Markdown 存放的 `.memory/` 记忆机制，以及基于 llama.cpp 的本地 Qwen3.8-27B 图像读取与聊天。所有运行时与模型落在 `.dependency/` 目录，可指向 127.0.0.1 全程本地运行；仅支持 Windows 10/11，需预装 Git。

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

- 代理循环：读取→搜索→编辑→运行测试→diff 检查点回滚
- 40 个内置技能（36 个带脚本），含音频、图像、视频与 TTS 流水线
- MCP 网关接入外部工具服务器，兼容 OpenCode/Codex/Cursor/Claude 的技能目录
- 本地部署：GGUF 模型与运行时集中在 .dependency/，可离线运行

## 适用场景

- 让代理在本地读取、修改代码并跑测试验证
- 用聊天直接调用音频/图像/视频等资产处理技能脚本
- 需要数据不出机器的本地推理编码助手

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
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 206 --> 254
    line [210, 216, 226, 233, 237, 238, 239, 240, 242, 243, 244, 245, 246, 248, 249, 248, 249, 250, 250]
```

2026-11-15 210 → 2026-12-14 250（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `b741caf78007` · [字段定义](../../DATASET.md)*
