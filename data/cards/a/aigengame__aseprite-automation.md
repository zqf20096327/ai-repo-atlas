# aigengame/aseprite-automation

⭐ 35 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aigengame/aseprite-automation) · [官网](https://aigengame.xyz/aseprite-automation/) · 组织维护

**让 AI agent 通过 CLI/Skill/MCP 操作 Aseprite 制作像素画**

SPA 是面向 AI agent 的 Aseprite 自动化工具，以 CLI、Agent Skill、MCP server 三种接入路径提供同一套底层操作：创建精灵、图层、帧、切片，绘制与调色板操作，动画时序与运动曲线，校验与帧比较，最后导出 PNG/GIF/精灵表/tileset。它以批处理模式运行独立的 Aseprite 安装，不打包 Aseprite 可执行文件；命令默认返回 JSON，结构化结果便于 agent 处理失败。需 Python 3.13+ 与 uv，MCP 为可选 extra。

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

- CLI / Agent Skill / MCP server 三种接入路径共享同一套操作
- 保留可编辑的 .aseprite 源文件并同时导出 PNG、GIF、精灵表、tileset
- 命令默认输出 JSON，带 validate/checks/findings 的结构化校验
- 批处理模式运行 Aseprite，无需驱动编辑器 UI

## 适用场景

- 让 AI agent 批量生成和修改游戏像素画资产并导出到引擎
- 在 agent 工作流中对保存的资产做结构化校验与帧比较
- 维护可编辑源文件的游戏资产管线（asset pipeline）

## 场景标签

 · 领域:游戏开发/资产工具

## 证据(README 行号)

> L9: SPA brings Aseprite to your agent workflows through a CLI, Agent Skill, or MCP server.
> L55: SPA runs Aseprite in batch mode. You do not need to drive the editor UI for supported
> L176: |**CLI**|Agents that run shell commands, scripts, and asset pipelines|`spa --help`|

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/aseprite-automation 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-03", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 26 --> 36
    line [27, 28, 29, 30, 32, 33, 35, 35]
```

2026-11-27 27 → 2026-12-26 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `61afd84aeae7` · [字段定义](../../DATASET.md)*
