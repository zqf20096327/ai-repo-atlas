# godot-fun/gai

⭐ 258 · GDScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/godot-fun/gai) · 个人维护

**用 Godot 游戏引擎构建的桌面 AI 编码代理，供开发者读写与验证代码**

整个应用以 Godot 场景实现，包含流式工具调用、内联 diff、文件树编辑器和 Git Bash 窗口。代理循环覆盖读取代码库、规划、编辑、运行命令与测试，每轮变更以检查点记录，可按文件恢复或整体回滚（需 Git）。附带 40 个技能（36 个含脚本），覆盖音频、图像、视频与 TTS；通过 llama.cpp 在本地运行 Qwen3.8-27B 读取图片与文本对话，支持 MCP 接入外部工具服务器。仅支持 Windows 10/11，所有依赖隔离在 .dependency/ 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理循环：读代码、规划、编辑、运行测试，每轮变更为可回滚检查点
- 后台代理在压缩期间维护 .memory/ 目录的 Markdown 记忆文件
- 通过 llama.cpp 本地运行 Qwen3.8-27B 读取图片，无上传
- 40 个技能（音频/图像/视频/TTS），兼容 OpenCode、Cursor、Claude 等其他代理

## 适用场景

- 让代理完成从探索代码库到编辑、验证、审查的完整任务
- 本地部署模型处理截图与对话，数据不出机器
- 通过 MCP 将任意工具服务器接入对话记录
- 复用 zfoo/ Godot 框架到其他 Godot 4.8 项目

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI coding agent built in Godot.
> L53: - 🧠 **An agent loop, not autocomplete.** Reads the codebase, plans, edits, runs commands and tests, then keeps goin
> L123: |`LlamServer`|Qwen3.8-27B via llama.cpp: local image reading and text chat (idle-released)|

## 星数曲线

```mermaid
xychart-beta
    title "godot-fun/gai 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-31", "2027-01-02"]
    y-axis "stars" 245 --> 258
    line [246, 248, 249, 248, 249, 250, 252, 253, 256, 257, 257]
```

2026-12-04 246 → 2027-01-02 257（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3ab9ed1a1e9f` · [字段定义](../../DATASET.md)*
