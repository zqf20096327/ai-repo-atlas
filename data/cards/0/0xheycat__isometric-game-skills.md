# 0xheycat/isometric-game-skills

⭐ 66 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/0xheycat/isometric-game-skills) · [官网](https://0xheycat.github.io/isometric-game-skills/demo/) · 个人维护

**为 AI 编码 agent 编写等距游戏技能的知识库（21 个 SKILL.md）**

将资深等距游戏开发流程编码为 21 个 SKILL.md 文件的知识集，供 Claude Code、Cursor、Codex 等 AI 编码 agent 按需加载。覆盖四条主线：ComfyUI/SDXL 美术生成（无缝地形、物件/建筑/8 向角色精灵）、资产处理（抠图、图集打包、autotiling）、引擎与渲染（2:1 网格数学、Canvas2D 渲染循环、深度排序）、玩法系统（A* 寻路、相机控制）。附带一个无依赖的单文件 Canvas2D demo、带单元测试的 iso.js 数学库与 CI 校验脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个 SKILL.md 组成从美术到可玩场景的流水线，含任务路由 meta-skill
- comfyui-lowvram-setup 提供可复现的 SDXL 12GB GPU 配置
- demo/ 提供单文件无依赖 Canvas2D 渲染器，GitHub Pages 可在线运行
- engine/iso.js 网格数学带单元测试并在 CI 中运行

## 适用场景

- 让 Claude Code/Cursor 等 agent 按流程生成等距游戏资产与渲染代码
- 参考 SKILL.md 规范为自己项目编写 agent 技能
- 直接运行 demo 学习等距网格数学与深度排序

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: The missing toolkit that teaches AI coding agents how senior game artists and engine programmers actually build isom
> L17: This repo is that knowledge, encoded as **SKILL.md** files an agent can load on demand. Point Claude Code, Cursor, 
> L65: **21 skills** covering the full isometric game pipeline, grouped by phase. Run them in order, or load just the one 

## 星数曲线

```mermaid
xychart-beta
    title "0xheycat/isometric-game-skills 星数(近 16 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 44 --> 68
    line [46, 47, 48, 49, 51, 53, 54, 55, 56, 57, 58, 59, 62, 65, 66, 66]
```

2026-11-13 46 → 2026-12-12 66（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0fb088524ba0` · [字段定义](../../DATASET.md)*
