# hanzhcn/laohan-skills

⭐ 20 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/hanzhcn/laohan-skills) · [官网](https://github.com/hanzhcn/laohan-skills/releases) · 个人维护 · 中文 README

**面向 AI 编程助手的 23 个中文实战技能包：内容获取与短视频创作**

遵循标准 Agent Skills 规范的技能集合，共 23 个技能，分四类：30+ 平台内容获取与联网查证（基于 opencli 2.2+/yt-dlp，含四层降级链）、短视频创作全流程（选题、写稿、违规检测、盲评、封面、录屏、多平台改写）、数字人与运营工作流、开发者辅助工具。支持 Claude Code、Antigravity、Codex、OpenClaw。通过 npx skills add 按需单装，README 建议先装 2-3 个以避免消耗上下文 Token；ffmpeg、yt-dlp、whisper.cpp 等为按需前置工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个技能覆盖内容获取、技术查证与短视频创作全流程
- 30+ 平台一站式内容获取，含四层降级链（平台直连→网页直读→登录态→自动化驱动）
- laohan-sousuo 强制 (verified: URL) 溯源与版本日期标注
- npx skills add 按需单装，支持 Claude Code / Antigravity / Codex / OpenClaw

## 适用场景

- 下载抖音、B站、YouTube 等平台视频或抓取评论
- 写口播稿前先联网查证 API 用法，避免旧记忆编造
- 从选题到写稿到违规检测到封面生成走完短视频流程
- 把一篇口播稿改写成抖音、小红书、公众号三平台版本

## 场景标签

`网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Agent 实战技能包** — 30+ 平台内容获取与技术查证 + 短视频内容创作全流程 + 数字人与开发者效率工具
> L14: 由 老韩AI 开源维护 · 抖音搜索「**老韩AI**」看实战教程 · 遵循标准 Agent Skills 规范，开箱支持 **Claude Code**、**Antigravity (Gemini)**、**Codex**、**

## 星数曲线

```mermaid
xychart-beta
    title "hanzhcn/laohan-skills 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-14", "2026-12-26", "2026-12-29"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-30 17 → 2026-12-29 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `b54c07f5f9f6` · [字段定义](../../DATASET.md)*
