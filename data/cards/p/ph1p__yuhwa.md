# ph1p/yuhwa

⭐ 3 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ph1p/yuhwa) · [官网](https://ph1p.github.io/yuhwa/) · 个人维护

**文本生成 SVG 图表的语言工具，支持 AI agent 起草与校验**

一种文本图表语言：几行 `.yu` 源文件即可渲染为 SVG，内置 24 种图类型（流程图、时序、甘特、看板、git 图等）。提供 CLI（render/check/lint/edit）、语言服务器 yuhwa-lsp、VS Code/Cursor/VSCodium/Zed 扩展及浏览器与 JavaScript API。为 AI agent 提供 `guide` 语法参考、`check --json` 诊断与 `render --text` 文本预览；支持 Mermaid 导入渲染、文档站插件（VitePress/Astro/Docusaurus 等）与从 git/sql/CSV 数据生成图。TypeScript 实现，无运行时依赖，Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 提供 guide/check/render --text 供 AI agent 起草与校验图表
- 可视化编辑器拖拽布局回写为 layout {} 块，重渲染保持位置
- 支持 Mermaid 渲染与转换为 yuhwa 源码
- 从 git 仓库、SQL schema、CSV 等数据源生成图表

## 适用场景

- 用文本在 README 和文档站中维护架构图与流程图
- 让 AI agent 起草图表并用 CLI 诊断自行修正
- 为文档站构建时批量渲染 markdown 内图表块
- 从现有代码库或数据库 schema 生成图表

## 场景标签

 · 领域:开发工具/图表与文档

## 证据(README 行号)

> L5: A few lines of text become a clean SVG that looks great out of the box. Make
> L10: Write a diagram yourself or ask your AI agent to draft one. The CLI gives it
> L84: - **Your agent can draw too.** Claude, Codex and Cursor can use `yuhwa guide`

## 星数曲线

```mermaid
xychart-beta
    title "ph1p/yuhwa 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `41f8ab2cdf92` · [字段定义](../../DATASET.md)*
