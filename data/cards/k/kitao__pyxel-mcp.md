# kitao/pyxel-mcp

⭐ 33 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/kitao/pyxel-mcp) · [官网](https://github.com/kitao/pyxel) · 个人维护

**让 AI agent 以 MCP 工具运行、观察、测量 Pyxel 复古游戏的 MCP 服务器**

pyxel-mcp 是一个 MCP 服务器：无头运行 Pyxel 脚本，按帧调度输入，在满足条件时停止，返回截图、像素网格、游戏状态、资产、音频与帧差等事实数据。提供 9 个带输入输出 schema 的工具，包括 API 查询、静态校验、运行观察、调色板/图像/瓦片地图/音频读取与帧差比较；支持 Pyxel 3 的 Cube 3D 程序观察。目标用户是使用 Claude Code、Codex、Gemini CLI、Cursor 等 MCP 客户端进行复古游戏开发与验证的开发者。限制：Python 3.11+，脚本工具不做不可信代码沙箱。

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

- 9 个 MCP 工具：运行、校验、API 查询与资产读取
- 按帧调度输入并以状态/截图/行追踪作为返回结果
- 读取调色板、图像库、瓦片地图与 WAV 音频（最长 60 秒）
- random_seed 支持可复现回放比较

## 适用场景

- 让 agent 玩 Pyxel 游戏并截图验证行为
- agent 检查 .pyxres 编辑器资产再开发游戏
- 定位崩溃或重置前的代码行与变量状态
- 用同一随机种子比较不同修改的回放结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Let AI agents play, watch, and measure Pyxel games.** pyxel-mcp is an MCP server that runs a Pyxel script headless
> L66: Python 3.11+ is required, and Pyxel >= 3.0.3 is installed as a dependency. Script tools execute local Python in sub

## 星数曲线

```mermaid
xychart-beta
    title "kitao/pyxel-mcp 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-22"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-23 32 → 2026-12-22 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `d60135bdb7a8` · [字段定义](../../DATASET.md)*
