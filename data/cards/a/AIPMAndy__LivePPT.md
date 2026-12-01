# AIPMAndy/LivePPT

⭐ 84 · Python · MIT · 推送 2026-11-27 · [GitHub](https://github.com/AIPMAndy/LivePPT) · [官网](https://aipmandy.github.io/LivePPT/) · 个人维护 · 中文 README

**给开发者把 Markdown/README 一键生成可翻页分享的 HTML 演示页**

以 Claude Code Skill 形式分发的演示页生成工具：输入 Markdown 或 README，通过 make 命令调用 render_plan_to_html.py 将内容渲染为单文件 HTML deck，支持翻页、导航点、进度条、键盘控制，可用 add_theme.py 生成主题 token CSS 实现同一内容切换主题风格，支持品牌名、封面副标题等参数。仓库首页 index.html 无需 Node.js 构建。作者在 README 中声明当前为 MVP，尚不支持复杂布局自动识别与一键导出静态站资源包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- build-from-readme：README 直接生成单文件 HTML deck
- build-showcase：一条命令生成 Markdown 内容与 HTML
- add_theme.py 生成主题 token CSS，支持主题切换
- 支持翻页、导航点、进度条、键盘控制

## 适用场景

- 把开源项目 README 或更新日志做成可分享的演示页
- 产品发布时快速产出可讲解的网页演示
- 同一内容切换不同视觉风格用于售前材料
- 把课程知识拆成节奏化翻页讲义

## 场景标签

 · 领域:开发效率/演示工具

## 证据(README 行号)

> L12: > **TL;DR｜一句话**：LivePPT 是 AI 酋长 Andy 开源的演示页生成 Skill。适合想把 README、更新日志或课程内容快速做成演示的开发者和创作者。它一条命令把 Markdown / README 变成
> L100: - `build-from-readme`：README 直接生成 HTML deck
> L102: - `render_plan_to_html.py`：把 Markdown 渲染为单文件 HTML deck

## 星数曲线

```mermaid
xychart-beta
    title "AIPMAndy/LivePPT 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 78 --> 85
    line [80, 83, 84, 79, 84, 84]
```

2026-10-29 80 → 2026-12-01 84（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d974ea27a666` · [字段定义](../../DATASET.md)*
