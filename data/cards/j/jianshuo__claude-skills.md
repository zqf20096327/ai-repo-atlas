# jianshuo/claude-skills

⭐ 153 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/jianshuo/claude-skills) · 个人维护 · 中文 README

**王建硕在 Claude Code 中使用的视频生产与公众号写作 skills 合集**

作者个人日常使用的 Claude Code skills 仓库，由 PostToolUse hook 自动从本地 ~/.claude/skills/ 镜像到 GitHub。技能围绕「视频创作 + 公众号写作」工作流组织：多机位对齐剪辑、音视频转写、字幕翻译、TTS 配音、横竖屏重构、长视频切片、YouTube 上传，以及微信公众号写作发布、VoiceDrop 语音备忘转文章、文章转竖屏解说短视频等。每个 skill 为带 frontmatter 的 SKILL.md + 脚本，靠触发词自动加载，可单独调用或串成流水线，兼容 SKILL.md 标准的多种 CLI agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 个 SKILL.md 格式 skill，覆盖视频转写/翻译/配音/多机位/切片/重构/上传流水线
- 微信公众号写作发布链路：润色、题图与解释图生成、md2wechat 上传草稿
- VoiceDrop MCP 接入：手机配对登录后使用 voicedrop.cn/mcp 的 44 个工具
- SKILL.md 为公开标准，兼容 Claude Code、OpenAI Codex CLI 等

## 适用场景

- 把拍摄的原始素材走完同步、剪辑、配音、烧字幕到上传的完整流程
- 把视频字幕或口述语音备忘挖成微信公众号文章草稿
- 把公众号文章转成 1080×1920 竖屏解说短视频
- 在 Codex CLI / Cursor 等兼容 agent 中复用这套 skill

## 场景标签

`语音合成` `语音识别` `图像视频处理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: 我（王建硕）日常在 Claude Code 里用的 skills。
> L34: `SKILL.md` 是 Anthropic 公开的 skill 格式标准（2025 年 10 月发布，2025 年 12 月被 OpenAI Codex 采纳），所以这套 skill 同样适用于:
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `2fbd04a2eb93` · [字段定义](../../DATASET.md)*
