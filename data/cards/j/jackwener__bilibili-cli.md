# jackwener/bilibili-cli

⭐ 1,235 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/jackwener/bilibili-cli) · 个人维护 · 中文 README

**终端里的 Bilibili CLI：供人类与 AI agent 浏览、检索、交互 B 站内容**

以命令行形式访问 Bilibili 的工具，覆盖视频详情、字幕获取、AI 总结、评论、音频提取（切分为 ASR 可用 WAV）、用户资料、搜索、热门排行、动态、收藏夹与点赞投币等写操作。关键机制包括三级认证（本地凭证/浏览器 Cookie 自动提取/扫码登录）、统一 envelope 的 --yaml/--json 结构化输出、非 TTY 默认 YAML 的 agent 友好配置，并自带 SKILL.md 可作为 AI agent 技能安装。字幕/收藏/互动等需登录，写操作需含 bili_jct 的凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三级认证：本地凭证、自动提取 Chrome/Firefox/Edge/Brave Cookie、终端扫码登录
- 主要查询命令支持 --yaml/--json 结构化输出，非 TTY 默认 YAML
- 自带 SKILL.md，可通过 npx skills add 安装为 AI agent 技能
- 音频提取并切分为 ASR 可用的 WAV 片段

## 适用场景

- 在终端浏览、搜索 B 站视频与用户并导出结构化数据
- 让 AI agent 拉取视频字幕做内容总结
- 提取视频音频并切分后用于语音识别
- 管理收藏夹、稍后再看与观看历史，执行点赞投币等互动

## 场景标签

 · 领域:开发者工具/内容平台 CLI

## 证据(README 行号)

> L8: A terminal-first Bilibili CLI for humans and AI agents — browse videos, subtitles, AI summaries, audio extraction, u
> L116: ## Use as AI Agent Skill
> L118: bilibili-cli ships with a `SKILL.md` that teaches AI agents how to use it.

## 星数曲线

```mermaid
xychart-beta
    title "jackwener/bilibili-cli 星数(近 21 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1183 --> 1238
    line [1187, 1190, 1191, 1192, 1194, 1200, 1199, 1202, 1205, 1207, 1209, 1212, 1214, 1217, 1220, 1221, 1222, 1224, 1233, 1234, 1234]
```

2026-12-10 1,187 → 2027-01-02 1,234（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5a291b30d99a` · [字段定义](../../DATASET.md)*
