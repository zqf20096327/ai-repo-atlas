# jianshuo/claude-skills

⭐ 149 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/jianshuo/claude-skills) · 个人维护 · 中文 README

**作者个人在 Claude Code 中使用的视频制作与公众号发布 skill 合集**

王建硕个人日常使用的 Claude Code skills 仓库，通过 PostToolUse hook 自动从本地 skills 目录镜像到 GitHub。技能围绕「视频创作 + 公众号写作」工作流组织：从拍摄素材、多机位对齐剪辑、音视频转写、字幕翻译配音，到文章转短视频、有声书合成、微信公众号排版上传，以及 X/Bluesky 等平台分发，共 40 余个以动冠词命名的 SKILL.md 技能。技能复制到 Claude Code 的 skills 目录即可用，也可通过 ClawHub 单独安装，兼容 OpenAI Codex CLI。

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

- 40 余个 SKILL.md 技能覆盖视频转写、翻译、配音、多机位剪辑到公众号/X 分发全流程
- 支持 ClawHub 单个安装或 cp 复制到 ~/.claude/skills/，即时生效无需重启
- SKILL.md 格式兼容 Claude Code、OpenAI Codex CLI、Cursor、Gemini CLI
- 通过 PostToolUse hook 自动 rsync 镜像本地 skills 到 GitHub

## 适用场景

- 把音视频素材转写、翻译、配音并烧录字幕成可上传的成片
- 从视频字幕或语音备忘挖掘成微信公众号文章草稿并排版上传
- 把公众号文章转成竖屏解说短视频或多章节 YouTube 书籍视频

## 场景标签

`工作流自动化` `语音识别` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L3: 我（王建硕）日常在 Claude Code 里用的 skills。
> L44: Claude Code skill 是一个带 frontmatter 的 `SKILL.md` 文件 + 一组脚本。当用户的请求匹配 skill 描述里的触发词（"翻译字幕"、"做封面"、"上传 YouTube"……）时，Clau
> L46: 这套 skill 大致围绕 **「视频创作 + 公众号写作」** 工作流：从原始拍摄素材 → 多机位对齐 → 自动剪辑 → 翻译配音 → 后期合成 → 平台分发。每个 skill 都做一件事，可以单独调用，也可以串成完整流水线。

## 星数曲线

```mermaid
xychart-beta
    title "jianshuo/claude-skills 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-11"]
    y-axis "stars" 138 --> 150
    line [139, 140, 141, 142, 144, 146, 147, 148, 149, 148, 149, 149]
```

2026-11-12 139 → 2026-12-11 149（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `7f70e94328a2` · [字段定义](../../DATASET.md)*
