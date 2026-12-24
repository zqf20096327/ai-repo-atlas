# aigengame/aseprite-automation

⭐ 35 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/aigengame/aseprite-automation) · [官网](https://aigengame.xyz/aseprite-automation/) · 组织维护 · 中文 README

**让 AI agent 通过 CLI/Skill/MCP 创建与导出 Aseprite 像素动画**

围绕 Aseprite 批处理模式构建的自动化工具，提供 CLI、Agent Skill、MCP server 三种接入路径，覆盖 sprite/layer/frame/cel 创建、绘制与滤镜、帧时序与运动设置、调色板与 tileset 处理、PNG/GIF/精灵表导出及保存后校验。命令默认返回结构化 JSON 便于 agent 处理失败。需 Python 3.13+、uv 及单独安装的 Aseprite（不捆绑可执行文件），可视化审美仍需人工查看导出结果。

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

- CLI、Agent Skill、MCP 三种接入方式共享同一套底层操作
- 命令默认返回结构化 JSON，支持 sprite validate 校验与帧对比
- 批量模式运行 Aseprite，无需驱动编辑器 UI
- 保留可编辑 .aseprite 源文件并同时导出 PNG/GIF/精灵表

## 适用场景

- 让 AI agent 按指令批量生成和修改像素画资源
- 为游戏资产管线自动化 sprite 动画的创建-校验-导出循环
- 保持可编辑源文件的同时向游戏导出精灵表与动画帧

## 场景标签

`图像生成` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: SPA brings Aseprite to your agent workflows through a CLI, Agent Skill, or MCP server.
> L54: SPA runs Aseprite in batch mode. You do not need to drive the editor UI for supported
> L176: |**Agent Skill**|Agents that need reusable guidance for the create–verify–export loop|SPA Skill|

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/aseprite-automation 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-03", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26 --> 36
    line [27, 28, 29, 30, 32, 33, 35, 35]
```

2026-11-25 27 → 2026-12-24 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d037aab7db7d` · [字段定义](../../DATASET.md)*
