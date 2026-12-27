# wonseokjung/connect-ai-writer

⭐ 18 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/wonseokjung/connect-ai-writer) · [官网](https://wonseokjung.github.io/connect-ai-writer/) · 个人维护

**为个人创作者从视频生成多平台图文帖的 AI 写作代理**

面向 solo 创业者与 YouTuber 的 AI 写作自动化代理：输入一段视频或一个话题，输出带来源的趋势调研、Naver 博客/Threads/X/LinkedIn/Instagram 帖文、配图与可选绘本 PDF。通过编码代理（Claude Code、Codex、Cursor 等）安装为技能，无需付费 API key。关键机制包括抽取用户用词的 voice sheet、写作前编辑简报、发布前检查平台字数规则与数字/引文一致性，并标注它只查数字与方向词、不查全部语义。发布停在草稿，需用户手动确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从视频生成 Naver/Threads/X/LinkedIn/Instagram 多平台帖文与配图
- 带来源的趋势与调研，逐数字标注出处句子
- voice sheet 从用户字幕提取用词习惯，帖文按其生成
- 发布前检查平台字数规则与数字/引文匹配，仅停草稿或经 --publish 发布

## 适用场景

- 把自己的教学视频一键转成多平台图文帖
- 一句话查趋势并写带来源的博客文章
- 给 7 岁孩子生成可打印的绘本 PDF

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **An AI writing automation agent for solo founders and YouTubers. Give it one of your videos, and it writes your Nav
> L16: To install, paste that line into your agent's chat (Claude Code, Codex, Antigravity, Cursor) and ask it to install.
> L18: All you install yourself is Node.js 20.19 or newer, Git and a coding agent. You do not need to know the terminal; y

## 星数曲线

```mermaid
xychart-beta
    title "wonseokjung/connect-ai-writer 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-24", "2026-12-27"]
    y-axis "stars" 8 --> 19
    line [9, 12, 13, 14, 15, 16, 17, 18, 18]
```

2026-11-28 9 → 2026-12-27 18（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c67960e183bc` · [字段定义](../../DATASET.md)*
