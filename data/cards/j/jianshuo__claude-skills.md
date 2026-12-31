# jianshuo/claude-skills

⭐ 153 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jianshuo/claude-skills) · 个人维护 · 中文 README

**作者个人在 Claude Code 中使用的视频制作与公众号写作 skill 合集**

王建硕个人维护的 Claude Code skills 仓库，由 PostToolUse hook 自动从本地 ~/.claude/skills/ 镜像到 GitHub。技能围绕「视频创作 + 公众号写作」流水线：音频转写、字幕翻译、TTS 配音、多机位对齐剪辑、横竖屏重构、批量上传 YouTube，以及微信公众号写稿/排版/上传、VoiceDrop 语音备忘转文章、X/Bluesky 等平台分发。SKILL.md 为 Anthropic 公开格式，兼容 OpenAI Codex CLI 等工具；通过复制目录到 skills 目录或 clawhub 安装。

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

- 22+ 个 wjs-* 技能覆盖视频本地化流水线：转写→翻译→配音→烧字幕→上传
- SKILL.md 格式兼容 Claude Code、OpenAI Codex CLI、Cursor、Gemini CLI 等
- 通过触发词自然语言或斜杠命令调用，无需重启即时生效
- 公众号发布技能自动生成题图、解释图与可粘贴 HTML

## 适用场景

- 把拍摄素材自动对齐剪辑成多机位成片
- 给视频生成目标语言字幕与配音
- 把视频字幕挖掘成多篇微信公众号文章草稿
- 批量上传视频到 YouTube

## 场景标签

`语音识别` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: 我（王建硕）日常在 Claude Code 里用的 skills。
> L44: Claude Code skill 是一个带 frontmatter 的 `SKILL.md` 文件 + 一组脚本。当用户的请求匹配 skill 描述里的触发词（"翻译字幕"、"做封面"、"上传 YouTube"……）时，Clau
> L46: 这套 skill 大致围绕 **「视频创作 + 公众号写作」** 工作流：从原始拍摄素材 → 多机位对齐 → 自动剪辑 → 翻译配音 → 后期合成 → 平台分发。每个 skill 都做一件事，可以单独调用，也可以串成完整流水线。

## 星数曲线

```mermaid
xychart-beta
    title "jianshuo/claude-skills 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-28", "2026-12-31"]
    y-axis "stars" 146 --> 154
    line [147, 148, 149, 148, 149, 150, 151, 152, 153]
```

2026-12-01 147 → 2026-12-31 153（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `ea8474ddd71a` · [字段定义](../../DATASET.md)*
