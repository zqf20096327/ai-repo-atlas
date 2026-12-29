# dashenbibi/tutorial-generator

⭐ 18 · MIT · 推送 2026-11-05 · [GitHub](https://github.com/dashenbibi/tutorial-generator) · 个人维护 · 中文 README

**AI Agent Skill：从任意 URL 自动生成图文/视频教程**

以 SKILL.md 定义的 AI Agent Skill，用户给 agent 一个 URL 与目标，agent 浏览网页、截图并记录经核验的操作步骤，产出 Markdown/HTML/PDF 教程，部分环境下可录制视频（配 TTS 旁白与 SRT 字幕）。登录场景由用户在浏览器中亲自操作，agent 不在对话中处理密码或验证码；默认输出为带截图的纯 Markdown，录制/TTS 工具缺失时降级为标注过的幻灯片。安装方式为 skills CLI（npx）或手动下载/克隆到各 agent 的 skills 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 SKILL.md 定义，由 Claude Code、Cursor、Codex、Hermes、Gemini CLI 等 agent 以自然语言驱动
- 截图经核验（检测空白/错误图片），输出 Markdown/HTML/PDF/视频多种格式
- 登录页由用户在浏览器直接登录，聊天中不处理密码与验证码
- 支持指定输出语言（中文/日文/西语等），默认跟随用户语言

## 适用场景

- 为 GitHub、Notion、Stripe 等 SaaS 产品自动生成功能使用图文指南
- 登录内部管理后台后生成团队入职 SOP 文档
- 为复杂文档站编译精简版快速上手指南
- 为电商站点记录注册、搜索、结账等操作流程

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: An AI skill for creating illustrated website tutorials. Give an agent a URL and a goal, and it can explore accessibl
> L38: Use with an agent that can load or read `SKILL.md`. Browser, session, recording, speech and document export support
> L178: **A**: It is an AI Agent Skill (defined in `SKILL.md`). Once installed, it is loaded into your agent (Claude Code,

## 星数曲线

```mermaid
xychart-beta
    title "dashenbibi/tutorial-generator 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-09", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 18, 18]
```

2026-11-30 16 → 2026-12-29 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fd0bd754e80c` · [字段定义](../../DATASET.md)*
