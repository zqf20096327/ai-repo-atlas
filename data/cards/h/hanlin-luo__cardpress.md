# hanlin-luo/cardpress

⭐ 4 · HTML · MIT · 推送 2026-12-09 · [GitHub](https://github.com/hanlin-luo/cardpress) · [官网](https://hanlin-luo.github.io/cardpress/) · 个人维护 · 中文 README

**把 Markdown/JSON 排成知识卡片 PNG 的渲染引擎**

面向需要产出知识卡片、小红书轮播图、代码与数据对比图的用户，CardPress 不调用生图模型，而是用确定性 HTML/CSS 排版引擎加本地 Headless Chrome 或纯浏览器 Web Studio，将 Markdown/JSON 渲染为 2x Retina PNG。提供 6 套主题、9 种卡片版式、4 种画幅，支持自动分页与溢出告警。零依赖：仅需 Python 3 标准库与本机 Chrome/Edge。附带 SKILL.md 可作为 Agent Skill 使用，另有 SkillPay 付费安装渠道，在线版与源码为 MIT。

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

- 确定性 HTML/CSS 排版渲染 2x Retina PNG，同一输入输出一致
- 6 套主题、9 种语义卡片版式、4 种原生画幅
- 零依赖：Python 3 标准库 + 本机 Chrome/Edge，无需 pip
- 附 SKILL.md，兼容 Claude Code / Codex / Cursor 等工具

## 适用场景

- 把技术笔记排版成小红书轮播图
- 生成含代码片段和 KPI 数字的知识卡片
- 作为 Agent Skill 让 Claude Code / Cursor 直接产出卡片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: 输入 Markdown 或结构化 JSON，通过确定性 HTML/CSS 排版引擎与本地 Headless Chrome（或纯浏览器离线 Web Studio）直接渲染 **2x Retina 高清 PNG**——中文、数字、代码
> L24: - **零依赖安装**：CLI 仅用 Python 3 标准库 + 本机已有的 Chrome / Edge / Chromium（无需 `pip install`、无需服务器、素材不上传）；在线版纯浏览器运行。
> L29: - **开箱即用 AI Agent Skill**：附带完整 `SKILL.md`，兼容 **Claude Code / Codex / Cursor / WorkBuddy / 豆包工作 / 千问办公 / Antigravity

## 星数曲线

```mermaid
xychart-beta
    title "hanlin-luo/cardpress 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `4e89f3bb6eda` · [字段定义](../../DATASET.md)*
