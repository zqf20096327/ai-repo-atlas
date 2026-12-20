# ythx-101/huatu-skill

⭐ 30 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/ythx-101/huatu-skill) · 个人维护 · 中文 README

**给 AI Agent 用的技能：把长文研究做成小红书图文或 ELI5 解释页**

一个面向支持 SKILL.md 的 Agent（以 Codex 为例）的视觉叙事技能包。提供两条产品路径：小红书轮播路径输出可编辑 JSON、HTML 预览、1080×1350 PNG 与逐页 QA；ELI5 解释器路径输出自包含响应式 HTML 并在双视口 Chromium 中验证。渲染由本地 Python 脚本与 Playwright 完成，不依赖网络与额外 API Key；内置 fail-closed 交付检查，阻止缺图、陈旧渲染或 BLOCKED QA 被当作成品，且不登录、不自动发布小红书。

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

- 两条输出路径：6–10 页小红书轮播 PNG 与 3–7 幕自包含 ELI5 HTML 解释器
- 本地 Playwright + Chromium 渲染，脚本不联网、不需额外 API Key
- fail-closed 交付检查（release_ready 判定）与溢出/对比度/浏览器错误 QA
- 支持六种视觉模式与可检查的 designManifest 设计意图记录

## 适用场景

- 把一篇长文或研究笔记拆成 6–10 页小红书图文卡片
- 为一页式、手机和桌面都能看的科普解释页生成自包含 HTML
- 需要中文排版可编辑、可复现，而非直接 AI 生图的内容制作

## 场景标签

 · 领域:内容创作/Agent 技能

## 证据(README 行号)

> L3: 画图 Skill（huatu-skill）是一个面向 Codex 等支持 `SKILL.md` 的 AI Agent 的视觉叙事 Skill：帮内容创作者把长文、研究笔记和草稿，做成可编辑、可验证的小红书图文轮播（1080×1350
> L13: 画图 Skill 先理解论点、关系与情绪，再选择两种产品路径之一：小红书轮播输出可编辑 JSON、HTML 预览、1080×1350 PNG 与 QA；ELI5 Visual Explainer 输出一个自包含响应式 HTML 与

## 星数曲线

```mermaid
xychart-beta
    title "ythx-101/huatu-skill 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-20"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-21 29 → 2026-12-20 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `05e170606511` · [字段定义](../../DATASET.md)*
