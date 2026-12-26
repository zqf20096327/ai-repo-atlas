# nurikw3/kinoform

⭐ 7 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/nurikw3/kinoform) · [官网](https://nurikw3.github.io/kinoform/) · 个人维护

**给 AI 生成的 Three.js 动画做时序检查并修复相机路径的 linter**

以无头方式运行 Three.js 场景（可选 Rapier 物理），逐帧记录并按 offscreen/occluded/penetration/floating/lighting/static 六条规则检查，输出带时间范围与修复建议的报告；相机越界问题可由内置算法直接计算新路径（不调用 AI）。通过 Claude Code 插件或 MCP 服务器把报告交回给 AI 让其自行修正，另提供五个 agent 工具与 CLI。README 自述为 0.1 版、API 可能变动，并列出若干检查盲区（WebGPU、正交相机、缩放等不支持）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐帧录制场景并按 6 条规则生成带时间范围与修复建议的报告
- 相机路径可由算法直接计算修复，不依赖 AI 调用
- 提供 Claude Code 插件与 MCP 服务器（5 个 agent 工具）
- storyboard 工具生成标注出界帧的 PNG contact sheet

## 适用场景

- 让 Claude Code 写完 3D 场景后自查相机与物体是否出镜
- 检查已有 Three.js 页面中主对象是否长时间被遮挡或悬空
- 从照片生成简化 3D 场景时核验物体运动是否符合描述

## 场景标签

 · 领域:开发者工具/3D 动画检查

## 证据(README 行号)

> L3: **AI can write a 3D animation, but it can't see it. Kinoform watches the result and tells the AI what went wrong, wh
> L44: The agent gets five tools: `lint_scene`, `lint_page`, `fix_camera`, `storyboard` (the PNG contact sheet above, bad 

## 星数曲线

```mermaid
xychart-beta
    title "nurikw3/kinoform 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-25 7 → 2026-12-26 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5edb05699984` · [字段定义](../../DATASET.md)*
