# HFZL4444/agy-bili

⭐ 91 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/HFZL4444/agy-bili) · [官网](https://glama.ai/mcp/servers/HFZL4444/agy-bili) · 个人维护 · 中文 README

**给 AI 编码代理读取 B 站视频字幕/评论的 MCP 服务器**

以 Python 实现的 Bilibili 只读读取插件与 MCP 服务器，面向 Google Antigravity、Claude Code、Codex 等 MCP 客户端。采用 Transcript-First 架构：解析视频链接并返回官方 AI 大纲、章节与 CC/AI 字幕（游标分页、关键词检索），读取热门/最新评论、弹幕、搜索与历史/收藏列表，并按需用 FFmpeg 生成关键帧拼图、音频或短片段。支持本地扫码登录与 cookie 自动轮换，直连 B 站接口并默认剥离代理环境变量以规避 -352/-412 限流。需 Python 3.10+，FFmpeg 为可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具集：字幕提取、评论雷达、弹幕、搜索、媒体抓帧等 8 个工具
- 扫码登录一次，本地保存凭据并在过期前自动轮换
- 弹幕密度峰值/均匀网格两种 6 帧拼图生成方式
- 默认剥离代理环境变量，规避海外 IP 限流

## 适用场景

- 让 AI 代理总结我刚才在 B 站看的视频
- 抓取教程视频的真实评论反馈（如失效提醒）
- 用一张拼图让代理快速浏览整个视频内容
- 导出带字幕与 AI 摘要的 Obsidian 笔记

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: **100% Read-Only, Transcript-First Bilibili Reader Plugin & MCP Server for Google Antigravity, Claude Code, and Code
> L15: `agy-bili` solves all three with a **Transcript First, On-Demand Vision** architecture inspired by `dsh-bilibili`, 
> L71: ## Using with Any Standard MCP Client (Claude Code / Codex / Cursor)

## 星数曲线

```mermaid
xychart-beta
    title "HFZL4444/agy-bili 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 14 --> 98
    line [21, 91]
```

2026-12-28 21 → 2026-12-30 91（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `11bdbc3adf3e` · [字段定义](../../DATASET.md)*
