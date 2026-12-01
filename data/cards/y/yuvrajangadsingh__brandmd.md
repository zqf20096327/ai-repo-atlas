# yuvrajangadsingh/brandmd

⭐ 74 · JavaScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/yuvrajangadsingh/brandmd) · [官网](https://www.npmjs.com/package/brandmd) · 个人维护

**CLI 工具：为 AI 编码代理提取网站设计系统生成 DESIGN.md**

从终端运行的 npm 工具：抓取任意网站页面，提取颜色、字体、间距、阴影、组件模式与布局规则，生成通过官方 @google/design.md linter 校验的 DESIGN.md，供 Claude Code、Cursor、Gemini CLI 等 AI 编码代理读取品牌上下文。支持多 URL 合并、CSS/Tailwind/JSON/HTML 输出、--agent 自动写入 agent 技能目录、MCP 服务器模式，以及 check 子命令做设计漂移检测。默认本地提取无需 API key；--vision 需 Gemini API key。反爬页面与登录墙按 fail-closed 规则拒绝输出。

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

- 提取网站设计系统并生成通过 @google/design.md lint 的 DESIGN.md
- 多种输出格式：CSS 变量、Tailwind v4 @theme、JSON、HTML 品牌指南
- MCP 服务器模式供 Claude Code/Cursor 在任务中调用
- check 子命令按颜色角色做设计漂移检测并接入 CI

## 适用场景

- 让 AI 编码代理生成符合品牌规范的 UI
- CI 中检测线上页面与设计规范的漂移
- 把网站品牌 tokens 转成 Tailwind v4 或 CSS 变量

## 场景标签

 · 领域:开发者工具/前端工程

## 证据(README 行号)

> L5: Stop Claude Code, Cursor, and Gemini CLI from guessing your UI. brandmd extracts any website's design system into a 
> L53: The tool takes one or more pages of a site (`urls`) and an optional `dark` flag, and refuses block pages and login 
> L122: DESIGN.md is an open spec (Apache 2.0) for encoding a design system in a format LLMs can read: YAML frontmatter wi

## 星数曲线

```mermaid
xychart-beta
    title "yuvrajangadsingh/brandmd 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-19", "2026-12-01"]
    y-axis "stars" 69 --> 75
    line [70, 71, 70, 71, 72, 73, 72, 73, 74, 74]
```

2026-10-29 70 → 2026-12-01 74（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9e223d03833e` · [字段定义](../../DATASET.md)*
