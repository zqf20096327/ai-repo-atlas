# heygen-com/skills

⭐ 626 · Shell · MIT · 推送 2026-12-08 · [GitHub](https://github.com/heygen-com/skills) · [官网](https://developers.heygen.com/docs/quick-start) · 组织维护

**让 AI 编码代理生成数字人视频的 HeyGen 技能包**

为 Claude Code、OpenClaw、Codex、Cursor 等 AI 编码代理提供三个技能：heygen-avatar（照片生成持久数字分身与声音）、heygen-video（从想法到脚本再到数字人口播视频）、heygen-translate（视频翻译配音，支持 175+ 语言与唇同步）。技能通过 AVATAR-<NAME>.md 文件共享状态，支持 CLI（API key 计费）与 MCP OAuth（套餐额度计费）两种认证模式，按优先级自动选择。安装无运行时依赖、无构建步骤，支持 gh skill install、clawhub、OpenClaw 插件、git clone 四种途径。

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

- 三个技能：数字分身创建、视频生成、视频翻译配音（175+ 语言）
- 支持 CLI/API key 与 MCP/OAuth 两种认证模式并自动判定优先级
- 技能间通过人类可读的 AVATAR-<NAME>.md 文件持久化分身状态
- 20 种策展视频风格推荐，适配 Claude Code/Cursor/Codex 等多种代理

## 适用场景

- 给 AI 代理装上'脸和声音'，生成个人介绍或产品发布视频
- 把文章或 PDF 要点转成数字人讲解视频
- 将已有视频翻译成多语言配音版本用于出海
- 为投资者或客户生成简短的数字人外联视频

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: AI agent skills for creating avatar videos. Your agent gets a face, a voice, and the ability to send video like a me
> L27: The repo ships three skills: `heygen-avatar`, `heygen-video`, and `heygen-translate`. Pick the install path that ma
> L143: |**heygen-translate**|Existing video → translated and dubbed version with voice cloning and lip-sync. 175+ languag

## 星数曲线

```mermaid
xychart-beta
    title "heygen-com/skills 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 567 --> 631
    line [572, 575, 577, 578, 581, 584, 585, 588, 591, 592, 598, 600, 604, 605, 608, 610, 611, 612, 617, 618, 622, 623, 624, 626]
```

2026-11-28 572 → 2026-12-27 626（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9330d1bfcc23` · [字段定义](../../DATASET.md)*
