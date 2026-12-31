# kitao/pyxel-mcp

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kitao/pyxel-mcp) · [官网](https://github.com/kitao/pyxel) · 个人维护

**让 AI agent 无头运行并观测 Pyxel 复古游戏的 MCP 服务器**

pyxel-mcp 是一个 MCP 服务器：以无头模式运行 Pyxel 脚本，按帧调度输入，在满足条件时停止，并返回截图、像素网格、游戏状态、素材、音频与帧差异等数据。提供 9 个工具，覆盖 API 查询、静态校验、带快照的运行、调色板/图像/瓦片/音频读取与帧对比；结果带输入输出 schema 与结构化错误。支持 Claude Code、Codex、Gemini、Cursor 等客户端注册，需 Python 3.11+，脚本工具不沙箱不受信代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个 MCP 工具：run、validate、lookup_api、四类素材读取器与帧差异比较
- 无头运行支持调度输入、停止条件、行级 trace 与状态快照
- 同一种子可复现重放，支持 screen_image/video/changes 多种快照
- 可读取 .pyxres 素材文件及 Pyxel/Cube 内置示例源码

## 适用场景

- 让 AI agent 自动试玩 Pyxel 游戏并截图分析
- AI 辅助调试：定位碰撞触发 game_over 的具体行与变量值
- 在校验游戏存在前检查编辑器素材与 API 用法

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Let AI agents play, watch, and measure Pyxel games.** pyxel-mcp is an MCP server that runs a Pyxel script headless
> L29: Register the stdio server with your client:

## 星数曲线

```mermaid
xychart-beta
    title "kitao/pyxel-mcp 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-26", "2026-12-31"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-12-02 32 → 2026-12-31 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d82f1d52a7d7` · [字段定义](../../DATASET.md)*
