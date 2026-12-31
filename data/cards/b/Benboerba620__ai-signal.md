# Benboerba620/ai-signal

⭐ 86 · Python · 推送 2026-12-29 · [GitHub](https://github.com/Benboerba620/ai-signal) · 个人维护 · 中文 README

**给 AI Agent 用户提供的 AI 一线信息源清单，Agent 据此生成个性化日报**

一份 Agent-first 的 AI 信息聚合清单：中央侧定时抓取 21 个播客频道、40 位人物的访谈、20 个 X 账号与 5 家官方博客，输出公开 JSON feeds；用户自己的 AI Agent（OpenClaw/Claude Code 等）读取 JSON 并按偏好生成日报，支持中文/英文/双语、三档详细程度与 Telegram/飞书/邮件推送。不需要内容 API key；本地反馈保存在 ~/.ai-signal/，缺失字幕的播客由维护者的本地 Whisper 补齐转录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中央抓取播客/X/博客输出公开 JSON feeds，用户侧 Agent 生成日报
- 人物追踪覆盖 40 位 AI 高管/分析师，按本周上传与标题守卫过滤
- 本地反馈文件保存 90 天偏好，不上传中央
- 内容抓取无需 API key，feed 拉取带 jsDelivr CDN 镜像回退

## 适用场景

- 每天让 Agent 推送一份按我口味定制的 AI 日报
- 跟踪特定 AI 人物在全网播客中的最新访谈
- 在国内网络环境无需 VPN 拉取 AI 信源
- 对日报内容说反馈，让后续推送更贴合兴趣

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5: 这是一份给 AI Agent 用户的精心筛选信息源。中央每天自动抓取播客、推文和博客；你的 Agent 读取 JSON，按你的口味生成日报。
> L7: **这份清单本身就是产品。**
> L66: > AI Signal 是 **Agent-first** 架构：中央只供料，不替每个用户生成最终日报。真正的总结、翻译、格式定制，都由用户自己的 Agent 完成。

## 星数曲线

```mermaid
xychart-beta
    title "Benboerba620/ai-signal 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-26", "2026-12-31"]
    y-axis "stars" 84 --> 87
    line [86, 85, 86, 86]
```

2026-12-10 86 → 2026-12-31 86（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `59c6e888dcc8` · [字段定义](../../DATASET.md)*
