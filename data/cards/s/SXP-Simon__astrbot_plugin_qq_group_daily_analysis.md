# SXP-Simon/astrbot_plugin_qq_group_daily_analysis

⭐ 570 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/SXP-Simon/astrbot_plugin_qq_group_daily_analysis) · [官网](http://heliannuits.me/astrbot_plugin_qq_group_daily_analysis/) · 个人维护 · 中文 README

**AstrBot 群聊分析插件：每日总结群聊并生成报告与漫画**

基于 AstrBot 的群聊分析插件，读取 QQ 官方机器人、Telegram、Discord、OneBot v11、Satori、飞书等平台的群消息，用 LLM 生成活跃度、话题、金句、用户画像等分析报告，支持图片/HTML/文本输出格式，可将分析结果改编为 14 种内置风格的连环漫画。提供内嵌 WebUI 管理面板、定时/增量分析任务、配置组继承机制、报告主题重绘与断点续跑，绘图侧支持多服务商预设与回退切换。依赖 AstrBot 宿主运行。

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

- LLM 提取群聊话题、金句与用户画像，生成图片/HTML 报告
- 分析结果改编为连环漫画，14 种内置风格并支持自定义分镜提示词
- 内嵌 WebUI 管理面板：总览、统计、消耗看板、任务监控与日志
- 多种生图服务商预设（Gemini、OpenAI Images、xAI、DashScope 等）与多条目优先级回退

## 适用场景

- 给 QQ/Telegram 群定时生成每日聊天总结日报
- 把群聊趣事自动改编成连环漫画发到群里
- 在 WebUI 里查看各群消息量与 LLM Token 消耗趋势

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: _✨ 一个基于 AstrBot 的智能群聊分析插件，支持 **QQ 官方机器人**、**Telegram**、**Discord**、**OneBot v11**、**Satori**、**飞书**。 ✨_
> L72: - **话题分析**: 使用LLM智能提取群聊中的热门话题和讨论要点
> L75: - **每日群漫画**: 将本次分析结果改编为趣味连环漫画，支持图生图参考图和独立绘图服务

## 星数曲线

```mermaid
xychart-beta
    title "SXP-Simon/astrbot_plugin_qq_group_daily_analysis 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 552 --> 571
    line [553, 554, 556, 557, 556, 557, 559, 561, 562, 564, 565, 566, 567, 568, 569, 570, 569]
```

2026-11-18 553 → 2026-12-17 569（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `7f6c6b11b44e` · [字段定义](../../DATASET.md)*
