# kitao/pyxel-mcp

⭐ 33 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kitao/pyxel-mcp) · [官网](https://github.com/kitao/pyxel) · 个人维护

**让 AI agent 通过 MCP 运行、观察 Pyxel 复古游戏的 MCP 服务器**

pyxel-mcp 是一个 MCP 服务器，以无头方式运行 Pyxel 脚本，按帧调度输入，满足停止条件后返回截图、像素网格、游戏状态、资源、音频与帧差等事实数据。提供 9 个工具：API 查询、静态校验、运行观察、调色板/图像/瓦片图/音频读取、帧差比较，并支持 Pyxel 3 的 Cube 3D 程序观察。需 Python 3.11+，工具在子进程中执行但不隔离不受信任代码。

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
- 按帧调度输入并支持 stop 条件与快照（PNG/网格/WAV）
- 支持 Pyxel Cube 3D 程序的运行与观察
- 提供 pyxel:// 资源 URI 读取示例源码与模式说明

## 适用场景

- 让 Claude Code 等 MCP 客户端玩并观察 Pyxel 游戏运行
- AI 辅助开发复刻像素游戏时验证画面与状态变化
- 在无窗口环境下读取游戏资源（调色板/瓦片图/音频）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Let AI agents play, watch, and measure Pyxel games.** pyxel-mcp is an MCP server that runs a Pyxel script headless
> L29: claude mcp add --scope user pyxel -- uvx pyxel-mcp
> L63: Python 3.11+ is required, and Pyxel >= 3.0.3 is installed as a dependency. Script tools execute local Python in sub

## 星数曲线

```mermaid
xychart-beta
    title "kitao/pyxel-mcp 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-12-04", "2026-12-09"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-10 32 → 2026-12-09 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9c99b7dce3a6` · [字段定义](../../DATASET.md)*
