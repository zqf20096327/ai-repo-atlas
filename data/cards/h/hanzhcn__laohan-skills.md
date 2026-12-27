# hanzhcn/laohan-skills

⭐ 20 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hanzhcn/laohan-skills) · [官网](https://github.com/hanzhcn/laohan-skills/releases) · 个人维护 · 中文 README

**内容创作者的 Agent 技能包：覆盖选题到成片与多平台内容获取**

面向 Claude Code / Codex / OpenClaw 的 Agent Skills 包，含 23 个技能，分三块：内容创作（选题、写稿、违规检测、校准、封面、分镜、录屏、B-roll 等 13 个）、内容获取（30+ 平台下载/搜索/转录 2 个）、开发者工作流工具（8 个）。技能用自然语言触发，通过 npx skills add 按需安装；多数技能可零依赖运行，部分需 opencli、yt-dlp、ffmpeg、硅基流动 API Key 等可选工具，校准技能依赖仓外上游引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个技能覆盖选题→写稿→审核→校准→封面→成片全流程
- laohan-xiazai 支持 30+ 平台下载/抓取/搜索，含平台路由与 6 种降级手段
- npx skills add 单技能按需安装，支持 Claude Code / Codex / OpenClaw
- 集成 yt-dlp、whisper.cpp、Playwright、ffmpeg 等 20+ 工具

## 适用场景

- 给短视频口播做从热点选题到成片的流水线
- 发布前检测抖音文案违规词并获取替换建议
- 把一个链接或视频转成多平台改写版本
- 让 AI 助手完成技术断言的联网查证与文档审查

## 场景标签

`AI 写作` `语音识别` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Agent Skills Pack** — Content creation pipeline + 30+ platform acquisition + dev tools
> L22: # 一键全装（23 个技能，需要 Claude Code、Codex 或 OpenClaw）
> L216: > 只需 Claude Code、Codex 或 OpenClaw 即可安装全部技能；部分技能另需下表的可选工具，laohan-jiaozhun 还需上游 cheat-on-content 引擎（不在本仓）。

## 星数曲线

```mermaid
xychart-beta
    title "hanzhcn/laohan-skills 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-14", "2026-12-26", "2026-12-27"]
    y-axis "stars" 16 --> 21
    line [17, 18, 19, 20, 20]
```

2026-11-28 17 → 2026-12-27 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `0b917545ffd0` · [字段定义](../../DATASET.md)*
