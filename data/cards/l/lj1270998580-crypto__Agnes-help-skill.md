# lj1270998580-crypto/Agnes-help-skill

⭐ 320 · HTML · 推送 2026-12-12 · [GitHub](https://github.com/lj1270998580-crypto/Agnes-help-skill) · [官网](https://ailabing.cn/tools/agnes-creative-space/) · 个人维护 · 中文 README

**给 Agent 用的 Agnes AI API 非官方文档与支持 Skill**

本仓库收录 Agnes AI 全模态 API（文本、图像、视频）的非官方帮助资源：一份整合官方接口信息的 API 文档（带版本号）和一个可放入 AI 工具 Skill 目录的通用支持 Skill。Agent 加载后可指导新用户接入、诊断 401/400/429 等错误码、排查视频排队与图像生成失败问题、说明 Thinking 与流式输出等用法，并在每次加载时检查 GitHub 更新提醒。同时提供浏览器版 Agnes 创意空间用于生图/生视频与自助排查。所有内容基于官方文档整理，非官方维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 兼容 OpenClaw、Claude Code、Codex、Hermes 等 9 款工具
- Agent 加载时自动检查 GitHub 最新 commit 提醒更新
- 文档覆盖三端点（Chat Completions/Responses/Anthropic 兼容 Messages）与模型下线迁移信息
- 附带浏览器版创意空间，无需搭建环境

## 适用场景

- 让 Agent 指导我接入 Agnes AI 的文本/图像/视频 API
- 让 Agent 帮我诊断 401/429 等调用错误与视频排队问题
- 在浏览器里直接体验生图与生视频

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: 本仓库是 Agnes AI API 的**非官方帮助资源集合**，包含完整 API 文档与通用支持 Skill，帮助开发者快速接入 Agnes AI 全模态 API（文本、图像、视频）。
> L61: |`SKILL.md`|通用支持 Skill|兼容 OpenClaw / Claude Code / Claude Desktop / Hermes / Codex / WorkBuddy / Cherry Studio / Op

## 星数曲线

```mermaid
xychart-beta
    title "lj1270998580-crypto/Agnes-help-skill 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-18"]
    y-axis "stars" 315 --> 321
    line [317, 316, 317, 319, 320, 320]
```

2026-11-19 317 → 2026-12-18 320（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `9ad6764173ef` · [字段定义](../../DATASET.md)*
