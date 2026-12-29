# lainshao/modern-ppt

⭐ 13 · HTML · AGPL-3.0 · 推送 2026-11-24 · [GitHub](https://github.com/lainshao/modern-ppt) · [官网](https://lainshao.github.io/modern-ppt/) · 个人维护 · 中文 README

**生成单文件 HTML 演示文稿的 Agent Skill，含 12 版式与 3 主题**

一个供 coding agent 使用的 Agent Skill，由 SKILL.md 菜谱、HTML 模板与排版规范文档组成：agent 读取大纲或文档后按内置规范生成单文件 HTML 演示文稿，浏览器打开即可放映，无需构建步骤。支持 12 个版式、3 套可切换配色、Chart.js 图表、count-up 数字、键盘/滚轮/触控翻页与缩略图索引。安装方式为 git clone 到 agent 的 skills 目录；要求宿主 agent 支持 Agent Skills 机制。衍生自 guizang-ppt-skill，整体采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个版式与 3 套放映时可一键切换的配色主题
- 产出单个 HTML 文件，浏览器打开即放映
- 内置排版与间距硬规范，约束生成风格一致性
- 兼容 Claude Code、Codex CLI、Gemini CLI、Cursor 等支持 Agent Skills 的 agent

## 适用场景

- 把大纲或文档快速转成可投屏的网页演示文稿
- 在 coding agent 里按统一视觉规范批量生成分享 deck
- 无 agent 环境下直接预览模板查看全部版式

## 场景标签

 · 领域:办公/演示工具

## 证据(README 行号)

> L5: > **Modern PPT is an open-source Agent Skill for generating polished, single-file HTML presentations from a prompt, 
> L63: - **是一个 skill**（菜谱+模板），不是一份做好的 PPT。装上后说「按 modern-ppt 做个 X 主题的分享 deck」，它按这套风格+规范帮你生成。

## 星数曲线

```mermaid
xychart-beta
    title "lainshao/modern-ppt 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-20", "2026-12-24", "2026-12-29"]
    y-axis "stars" 11 --> 14
    line [13, 12, 13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7d94a2798177` · [字段定义](../../DATASET.md)*
