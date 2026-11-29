# arifszn/slide-wright

⭐ 75 · JavaScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/arifszn/slide-wright) · 个人维护

**让编码 agent 从主题生成演示文稿的技能，支持导出 PPT/PDF**

以 SKILL.md 格式分发的 agent 技能：输入主题、笔记或大纲，agent 先设计多个方案并以标题页+内容页两页幻灯片做预览供用户挑选，再生成完整演示文稿。产物为单个自包含 HTML 文件（基于 reveal.js 类引擎），可在浏览器演示、修改、导出为 PowerPoint（文字为可编辑文本框）或 PDF，或部署到 Surge/Vercel/Netlify 等静态主机。支持 Claude Code、Codex、Cursor 等 agent，导出脚本需 Node 18+ 与 Chrome/Edge。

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

- 每次为 deck 定制主题（配色、字体、布局），无模板库
- 多设计方向的两页真实预览供比较挑选
- 导出 PPTX/PDF 或部署到静态主机
- 支持修改任何基于 reveal.js 的已有 deck

## 适用场景

- 用编码 agent 快速生成主题演讲或季度汇报
- 对比多个设计方向后再产出完整 deck
- 将 deck 导出为 PowerPoint 或 PDF 分享

## 场景标签

 · 领域:演示文稿/办公工具

## 证据(README 行号)

> L19: slide-wright is an agent skill that turns a topic, rough notes or an outline into a presentation. It designs a new 
> L21: The result is one HTML file. Present it in a browser, export it to PowerPoint or PDF, or deploy it to a live URL. s

## 星数曲线

```mermaid
xychart-beta
    title "arifszn/slide-wright 星数(近 10 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-25", "2026-11-27", "2026-11-29"]
    y-axis "stars" 62 --> 76
    line [64, 65, 66, 63, 67, 72, 73, 74, 75, 75]
```

2026-10-27 64 → 2026-11-29 75（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `7dc95c9ca695` · [字段定义](../../DATASET.md)*
