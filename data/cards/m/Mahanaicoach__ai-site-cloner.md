# Mahanaicoach/ai-site-cloner

⭐ 67 · JavaScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/Mahanaicoach/ai-site-cloner) · 个人维护

**用 AI agent 把任意网站克隆为 Next.js 应用的技能流水线**

以 Claude Code 等 AI 编码工具技能（skill）形式提供的网站克隆流水线：爬取站点后用 Playwright 脚本测量计算样式与响应式行为，从 JSON 生成可审计的组件规格，在 git worktree 中并行派发 builder agent，再以 pixelmatch 评分的手机/平板/桌面三档像素 diff QA 循环，每节须达到 95% 才通过。产出为可维护的 Next.js 16 + Tailwind v4 组件化代码库，`/restyle` 可换品牌而不动布局。要求 Node 22+，提供 Docker 运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 脚本测量的计算样式提取，AI 不猜测 CSS 值
- git worktree 并行 builder agent 与 lint 规格门禁
- pixelmatch 评分 QA（每节每视口 95% 阈值），compare.mjs 定位差异 CSS 属性
- 技能同步到 Claude Code/Cursor/Copilot/Gemini CLI 等 12 种工具

## 适用场景

- 把自有网站的旧平台迁移为 Next.js 应用
- 找回丢失源码的网站的可维护代码库
- 学习生产级站点如何用组件与样式构建

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Point AI at any website. Get a pixel-accurate, working Next.js clone back — measured, not eyeballed.**
> L7: One command. `/clone-website` turns Claude Code (or Cursor, Copilot, Gemini CLI — 12 tools supported) into a full cl
> L117: The two skills are written once in `.claude/skills/` and synced to every other tool's native format (`node scripts

## 星数曲线

```mermaid
xychart-beta
    title "Mahanaicoach/ai-site-cloner 星数(近 18 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-01"]
    y-axis "stars" 16 --> 71
    line [22, 23, 31, 32, 20, 52, 54, 56, 57, 59, 60, 61, 63, 64, 65, 66, 67, 67]
```

2026-10-29 22 → 2026-12-01 67（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `30c971b2c668` · [字段定义](../../DATASET.md)*
