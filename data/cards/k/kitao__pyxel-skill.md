# kitao/pyxel-skill

⭐ 16 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kitao/pyxel-skill) · [官网](https://github.com/kitao/pyxel-mcp) · 个人维护

**面向 AI 编码代理的 Pyxel 复古游戏开发技能包**

一个 Agent Skill，让 Claude Code 等 AI 客户端能够制作和试玩 Python 编写的 Pyxel 复古游戏，覆盖动画精灵、tilemap 到 Pyxel Cube 场景；配套 pyxel-mcp MCP 服务器使代理能执行一步操作、查看屏幕变化前的画面并在修复后重放同一操作。包含指南、示例和无头截图的 PNG 审查工具，审查工具可脱离 MCP 服务器独立运行。要求 Python 3.11+，MCP 服务器自行安装 Pyxel 3.0.8+。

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

- Claude Code 插件形式分发，含 /pyxel:pyxel 技能与 pyxel MCP 服务器配置
- MCP 服务器支持无头试玩：执行操作、截图对比、修复后重放
- PNG 审查工具对比动画帧、检查调色板与透明度、拼合 8×8 tile
- 附游戏设计、精灵、背景、音乐等主题的指南与示例

## 适用场景

- 让 AI 代理帮我搭建和修改 Pyxel 像素游戏
- 自动复现滚动时 HUD 分数消失这类 bug 并验证修复
- 审查我画的四帧行走动画和 tilemap 是否符合调色板规则

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: An Agent Skill for making and playtesting Pyxel games in Python, from animated sprites and tilemaps to Pyxel Cube sc
> L22: The plugin includes both the skill (`/pyxel:pyxel`) and the `pyxel` MCP server configuration. The server uses `uvx`

## 星数曲线

```mermaid
xychart-beta
    title "kitao/pyxel-skill 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-31"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2026-12-31 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `e2d2c43f4b0c` · [字段定义](../../DATASET.md)*
