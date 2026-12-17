# arifszn/slide-wright

⭐ 75 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/arifszn/slide-wright) · 个人维护

**用编码 agent 从主题生成演示文稿的技能**

一个 SKILL.md 格式的 agent 技能：输入主题、笔记或大纲，agent 每次为幻灯片设计新主题，先在浏览器中展示两个样张的多个设计方向供选择，再生成完整演示文稿。产出为单个自包含 HTML 文件（基于 reveal.js），可在浏览器放映、导出为 PowerPoint 或 PDF、部署到静态托管。支持 Claude Code、Codex、Cursor、OpenCode、Gemini CLI 等支持 SKILL.md 的 agent；包含演讲者备注、动画选项与后续修改已有幻灯片的能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次生成定制主题，无模板库，支持指定品牌色/字体
- 先生成多个设计方向的同两张样张供挑选
- 单个自包含 HTML 文件，可导出 PPTX/PDF 或部署到静态托管
- 可修改任何基于 reveal.js 的既有演示文稿

## 适用场景

- 用编码 agent 快速从大纲生成汇报或分享用幻灯片
- 对比多个设计方向后再生成完整 deck
- 将 HTML 幻灯片导出为 PowerPoint 或 PDF 分发

## 场景标签

 · 领域:办公/内容生成

## 证据(README 行号)

> L19: slide-wright is an agent skill that turns a topic, rough notes or an outline into a presentation. It designs a new 
> L21: The result is one HTML file. Present it in a browser, export it to PowerPoint or PDF, or deploy it to a live URL. s

## 星数曲线

```mermaid
xychart-beta
    title "arifszn/slide-wright 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-25", "2026-11-27", "2026-12-17"]
    y-axis "stars" 72 --> 76
    line [73, 74, 75, 75]
```

2026-11-18 73 → 2026-12-17 75（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `56db9868b65c` · [字段定义](../../DATASET.md)*
