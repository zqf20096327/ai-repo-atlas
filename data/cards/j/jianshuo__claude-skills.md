# jianshuo/claude-skills

⭐ 151 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/jianshuo/claude-skills) · 个人维护 · 中文 README

**视频制作与公众号写作的 Claude Code 技能集**

作者王建硕在 Claude Code 中日常使用的 skill 集合，由 PostToolUse hook 自动从本地目录镜像到 GitHub。围绕「视频创作 + 公众号写作」工作流：多机位对齐剪辑、音视频转写、字幕翻译、TTS 配音、横竖屏转换、长视频切片，以及公众号文章撰写、VoiceDrop 语音备忘挖矿成文、X/Bluesky 等平台分发。每个 skill 是带 frontmatter 的 SKILL.md + 脚本，靠触发词自动加载，可单独调用或串成流水线。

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

- 覆盖视频本地化流水线：转写→翻译→配音→烧字幕→上传
- 语音备忘经 R2 收件箱自动转写并挖掘成公众号草稿
- 兼容 Claude Code / OpenAI Codex CLI / Cursor / Gemini CLI 的 SKILL.md 格式
- 可经 clawhub 命令行安装单个 skill，或复制目录即用

## 适用场景

- 把拍摄素材自动剪成多机位成片并发布 YouTube
- 把口述录音转成公众号文章草稿
- 给视频做翻译配音并烧录字幕
- 把公众号文章转成竖屏解说短视频

## 场景标签

`语音合成` `语音识别` `图像视频处理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L44: Claude Code skill 是一个带 frontmatter 的 `SKILL.md` 文件 + 一组脚本。当用户的请求匹配 skill 描述里的触发词（"翻译字幕"、"做封面"、"上传 YouTube"……）时，Clau
> L46: 这套 skill 大致围绕 **「视频创作 + 公众号写作」** 工作流：从原始拍摄素材 → 多机位对齐 → 自动剪辑 → 翻译配音 → 后期合成 → 平台分发。每个 skill 都做一件事，可以单独调用，也可以串成完整流水线。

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `c49e7e221372` · [字段定义](../../DATASET.md)*
