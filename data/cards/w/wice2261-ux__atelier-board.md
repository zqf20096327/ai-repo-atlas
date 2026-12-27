# wice2261-ux/atelier-board

⭐ 15 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/wice2261-ux/atelier-board) · [官网](https://wice2261-ux.github.io/atelier-board/) · 个人维护 · 中文 README

**面向 AI 图像创作者的可视化构图与批改画布，生成结构化提示词**

Atelier Board 是一个运行在浏览器中的实时交互画布，把构图、透视、灯光、多参考图拼贴与迭代修改从纯文字往返转为可视化操作，并输出语义化提示词简报、标注 PNG 与原生 ComfyUI .workflow.json。通过 MCP Apps、Local Bridge（HTTP+SSE）、DeepSeek Harness 侧边栏插件或离线单文件 HTML 与 AI agent 双向同步；提供 EN/中文双语界面、Simple/Pro 渐进展示，以及 FIX/ADD/MOVE/KEEP/DEL 的批改循环。需 Node.js 20+ 构建或 npx 直接运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 ComfyUI/A1111/NovelAI/WebP/JPEG PNG 元数据自动恢复提示词与采样设置
- 导出 100% 原生 ComfyUI LiteGraph .workflow.json，零自定义节点依赖
- 多参考图拼贴（Ref A–F）+ 构图辅助线 + 8 种构图模板
- 多轮提示词快照历史与词级 Diff，及 AI 建议框人工确认机制

## 适用场景

- 不会摄影术语也能通过画框和灯光箭头把视觉直觉变成提示词
- 从已有生成图恢复 prompt 并做多轮局部修改迭代
- 为 ComfyUI 直接生成可用的区域条件工作流文件
- 离线环境下用单文件 HTML 配合任意网页 AI 使用

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A real-time interactive composition & critique board for AI image prompting.**
> L14: Atelier Board turns framing, lighting, multi-image references, and iterative image edits from vague text back-and-f

## 星数曲线

```mermaid
xychart-beta
    title "wice2261-ux/atelier-board 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 7 --> 15
    line [8, 9, 10, 11, 12, 13, 14, 14]
```

2026-12-06 8 → 2026-12-27 14（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `58d75c0a6b19` · [字段定义](../../DATASET.md)*
