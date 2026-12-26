# 123zhaozheng/SlideForge

⭐ 100 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/123zhaozheng/SlideForge) · 个人维护 · 中文 README

**Agent 技能：把文档或扁平 AI 幻灯片转为原生可编辑 PPTX**

以 SKILL.md 形式分发的 Agent-first 技能，配合 Claude Code、Cursor 等 Agent 运行：读取 brief 文档、背景模板或已有扁平幻灯片图片，经四层原生重建（用户背景层、OOXML 矢量层、透明 AI 组件层、可编辑文字层）生成 100% 原生可编辑的 .pptx。组件生成按批拆分 sprite sheet 并做样式锁定，alpha 抽取后通过真实 PowerPoint/WPS/LibreOffice 渲染回 PNG 做视觉 QA。依赖 Python 3.10+ 与 OpenAI 兼容图像生成 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层原生 PPTX 重建：矢量形状、透明组件、CJK 字体标签显式写入
- 多批次 sprite sheet 生成（每批 ≤8 图标）与 style_ref/palette_lock 样式锁定
- solid/soft_fade 两种 alpha 抽取模式与棋盘格预览 QA
- 真实 PowerPoint/WPS/LibreOffice 渲染回环校验排版与对齐

## 适用场景

- 把 AI 生成的扁平幻灯片图转成可逐对象编辑的 PPTX
- 从文档大纲快速生成带企业模板背景的汇报幻灯片
- 需要中文（CJK）文字不回退、逐元素可编辑的演示文稿制作

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10:  An Agent-first skill that builds layered PowerPoint decks from AI component sprite sheets and OOXML vector code, v
> L150: SlideForge ships as a standard Agent Skill (`SKILL.md`) compatible with Claude Code, Cursor, Codex, and Antigravit
> L71: |**Mode A · Direct-Design**|Brief/document + optional background template|Skip full-slide blueprint → plan layout →

## 星数曲线

```mermaid
xychart-beta
    title "123zhaozheng/SlideForge 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 1 --> 109
    line [10, 71, 69, 72, 96, 98, 99, 100, 100]
```

2026-11-27 10 → 2026-12-26 100（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4311d3b63329` · [字段定义](../../DATASET.md)*
