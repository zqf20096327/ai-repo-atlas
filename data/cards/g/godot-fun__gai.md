# godot-fun/gai

⭐ 257 · GDScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/godot-fun/gai) · 个人维护

**基于 Godot 引擎构建的桌面 AI 编码 agent，供开发者在本地改代码**

以 Godot 场景实现的编码 agent：读取代码库、规划、编辑、运行命令与测试、生成 diff，并可在 Git 支持下回滚检查点。记忆以 `.memory/` 的 Markdown 存储，后台 agent 在压缩时合并；内置 40 个技能（36 个带脚本）覆盖音频、图像、视频、TTS 等，支持 MCP 服务器接入工具。依赖 Godot 4.8、Python 3.14、Node.js 24 全部放置在 `.dependency/`，可指向本地 llama.cpp 服务实现全离线运行。仅支持 Windows 10/11。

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

- agent 循环：探索→搜索→编辑→验证→审查，每轮对话即检查点可回滚
- 本地部署：GGUF 模型经 llama.cpp 落在 .dependency/，数据不出机器
- 40 个资产技能（音频/图像/视频/TTS）+ MCP 工具接入
- 可复用的 zfoo GDScript 框架（OpenAI 兼容聊天、网络、音频等模块）

## 适用场景

- 在本地桌面环境让 agent 读取代码库并自动完成修改与测试
- 完全离线使用本地模型进行图像识别与对话编码
- 把技能目录或 AGENTS.md 同步给 OpenCode/Cursor/Claude 等其他 agent

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI coding agent built in Godot.
> L14: > **The loop** — read the code, look things up, change it, run the tests, show the diff, and revert with `git` when
> L17: > **Local deployment** — the engine, runtimes, and GGUF models land in `.dependency/`; point chat at `127.0.0.1` an

## 星数曲线

```mermaid
xychart-beta
    title "godot-fun/gai 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 244 --> 258
    line [245, 246, 248, 249, 248, 249, 250, 252, 253, 256, 257, 257]
```

2026-12-03 245 → 2027-01-01 257（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b548f524578a` · [字段定义](../../DATASET.md)*
