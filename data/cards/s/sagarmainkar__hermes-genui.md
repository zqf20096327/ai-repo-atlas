# sagarmainkar/hermes-genui

⭐ 268 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/sagarmainkar/hermes-genui) · 个人维护

**Hermes Agent 聊天回复中绘制图表/表格/计算器的 GenUI 插件**

以 Hermes Agent 插件形式提供的生成式 UI 层：让 agent 在 Hermes Desktop/Webapp 的聊天回复里直接绘制图表、表格、逐日计划、照片条、带实时图表的计算器、表单、可记忆勾选状态的清单、逐步讲解，0.6 版新增全屏演示幻灯片、翻页笔记、数字动画与视频播放。模型决定展示什么，插件负责呈现样式，输出遵循明暗主题与本地数字格式。通过 hermes plugins install 安装，需 Hermes 0.22.5+，Telegram/CLI 场景回退为文本。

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

- 在聊天回复中绘制交互式图表、表格、计划、计算器、表单与清单
- 0.6 版支持最多 12 页幻灯片全屏演示、翻页笔记与数字动画
- 模型决定内容、插件统一呈现样式，适配明暗主题与本地数字格式
- 支持手机端展示，Telegram/CLI 等无法绘制的场景回退为 Markdown 文本

## 适用场景

- 在 Hermes Desktop 里用图表对比股票行情而不是纯文字
- 让 agent 生成带交互滑块的 401(k) 计算器做方案比较
- 为学生生成带章节和插图的翻页式学习笔记
- 在手机上的 Hermes 应用中查看聊天里的看板页面

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Ask "How's the market?" and get a chart, not a paragraph.** Hermes GenUI lets your Hermes agent answer with
> L10: **real, interactive UI** inside Hermes Desktop and the Hermes Webapp: charts, tables, day-by-day plans, photo strip
> L35: The model decides **what** to show. The plugin decides **how** it looks, so every answer comes out in one

## 星数曲线

```mermaid
xychart-beta
    title "sagarmainkar/hermes-genui 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 134 --> 280
    line [146, 159, 171, 173, 176, 180, 184, 194, 195, 197, 199, 202, 204, 210, 214, 219, 224, 225, 228, 235, 239, 259, 268]
```

2026-12-02 146 → 2026-12-31 268（+122）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `7ec110d40af2` · [字段定义](../../DATASET.md)*
