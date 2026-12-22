# jianshuo/claude-skills

⭐ 151 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jianshuo/claude-skills) · 个人维护 · 中文 README

**王建硕日常使用的 Claude Code 视频创作与公众号写作 skills 集**

作者个人在 Claude Code 中使用的 skills 仓库，通过 PostToolUse hook 从本地 ~/.claude/skills 自动镜像到 GitHub。每个 skill 是带 frontmatter 的 SKILL.md 加脚本，由触发词匹配自动加载或斜杠命令显式调用。围绕「视频创作 + 公众号写作」流水线：多机位对齐剪辑、音视频转写、字幕翻译配音、长视频切片、文章转竖屏视频，以及微信公众号润色上传、VoiceDrop 语音转文章、X/Twitter 分发等。SKILL.md 为公开格式标准，同样适用于 OpenAI Codex CLI 等环境。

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

- 20+ 个 wjs-* skills 覆盖转写/翻译/配音/多机位/切片/横竖屏互转等视频工序
- 公众号写作流水线：润色、题图生成、HTML 排版并上传草稿
- VoiceDrop MCP 接入：44 个工具，含手机配对登录与 prompt 盲评晋级机制
- 支持触发词自然调用或斜杠命令，复制目录即装无需重启

## 适用场景

- 把拍摄素材走完对齐、剪辑、字幕、配音到上传的完整流程
- 把视频或语音备忘挖成多篇公众号文章并排版上传
- 把公众号文章转成竖屏解说短视频分发多平台
- 在 Codex CLI 等兼容环境复用这套 SKILL.md 技能

## 场景标签

`语音识别` `视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L44: Claude Code skill 是一个带 frontmatter 的 `SKILL.md` 文件 + 一组脚本。当用户的请求匹配 skill 描述里的触发词（"翻译字幕"、"做封面"、"上传 YouTube"……）时，Clau
> L46: 这套 skill 大致围绕 **「视频创作 + 公众号写作」** 工作流：从原始拍摄素材 → 多机位对齐 → 自动剪辑 → 翻译配音 → 后期合成 → 平台分发。每个 skill 都做一件事，可以单独调用，也可以串成完整流水线。
> L79: |`wjs-transcribing-audio`|音视频转字幕（原语言）|视频/音频 → 同语言 SRT|

## 星数曲线

```mermaid
xychart-beta
    title "jianshuo/claude-skills 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-19", "2026-12-22"]
    y-axis "stars" 141 --> 152
    line [142, 144, 146, 147, 148, 149, 148, 149, 150, 151, 151]
```

2026-11-23 142 → 2026-12-22 151（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e06cdff1c40c` · [字段定义](../../DATASET.md)*
