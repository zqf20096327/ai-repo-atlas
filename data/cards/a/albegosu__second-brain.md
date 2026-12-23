# albegosu/second-brain

⭐ 21 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/albegosu/second-brain) · [官网](https://albegosu.github.io/second-brain/) · 个人维护

**个人 UI 灵感收藏引擎：视觉模型整理成私有 wiki 并生成 DESIGN.md**

从任意应用分享帖子、网页、截图或照片，视觉模型读取画面、从像素测量配色，将内容按设计/功能/工具/实践归档到私有 wiki 仓库，并统计重复选择形成 taste profile，生成设计 tokens 形式的 DESIGN.md 与编码 agent 规则的 AGENTS.md。默认通过 GitHub Actions 运行 worker，也可在本地 Mac 或 Supabase inbox 运行；README 列出模型生成 wiki 可能过度概括、静态帧无法测量时长、Instagram/LinkedIn 依赖浏览器 cookies 等已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 视觉模型从像素测量配色并按封闭词表分类归档
- 生成 contrast-checked、lint-clean 的 DESIGN.md 设计 tokens
- 通过 MCP 只读服务器接入 Cursor、Codex、VS Code、Gemini CLI 等多个 agent
- GitHub Actions 默认运行，无需自有电脑常开

## 适用场景

- 把刷到的 UI 灵感自动整理成可检索的私有 wiki
- 让 Claude Code 等编码 agent 按我的品味生成 DESIGN.md 并据此构建界面
- 用 iOS Shortcuts 或 Android 分享面板一键收藏设计素材

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: **Save UI inspiration from any app. A vision model curates it into a private wiki
> L10: - **Curated, not dumped.** A vision model reads the frames, measures the palette
> L13: - **Your DESIGN.md.** The taste, any saved style or a collection of yours becomes a

## 星数曲线

```mermaid
xychart-beta
    title "albegosu/second-brain 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-23"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-24 18 → 2026-12-23 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `86cf751fc26e` · [字段定义](../../DATASET.md)*
