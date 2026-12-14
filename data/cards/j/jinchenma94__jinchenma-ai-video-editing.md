# jinchenma94/jinchenma-ai-video-editing

⭐ 122 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jinchenma94/jinchenma-ai-video-editing) · 个人维护 · 中文 README

**给 AI Agent 用的中文口播视频剪辑 Skill，产出字幕版或动效成片**

一个安装在本地、供能读取文件和运行终端的 AI Agent（如 Codex）调用的剪辑 Skill：Agent 先用 mlx-whisper 把中文口播转成逐字稿，用户审定后按确认稿剪切原声、调停顿、烧录字幕，导出纯字幕版；暗黑科技风则按分镜用 HyperFrames 渲染数十种 MG 动画组件与音效。工作流以 SKILL.md 为入口，支持飞书或本地 Markdown 审稿，依赖 uv、FFmpeg、Node.js 22+，完整流程在 Apple 芯片 Mac 上验证。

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

- mlx-whisper 中文转写与字幕对齐，首次转写后模型本地处理音频
- 用户划掉重录句后按审定稿剪原声、调停顿并烧录字幕
- 暗黑科技风提供数十个动效组件与 25 种动作音效，按分镜渲染
- 以 SKILL.md 为流程入口，支持飞书或本地 Markdown 两种审稿方式

## 适用场景

- 把中文口播原片交给 Agent 剪出带字幕的成片
- 用本地画面、数据和录屏做暗黑科技风格的科普讲解视频
- 先出带时间码的粗剪，反馈节奏后再导出定稿

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: 这是一个给 AI Agent 用的本地中文口播剪辑 Skill。把原片交给 Agent，说「帮我剪个视频」，它会先把口播转成逐字稿。你划掉重录的句子，它按审定稿剪原声、调停顿、加字幕。选 **纯字幕** 就可以在确认粗剪后导出；选 
> L5: **先看设备。** 完整剪辑流程已在 Apple 芯片 Mac 上验证。基础剪辑用 uv、MLX Whisper 和 FFmpeg；暗黑科技风另外用 Node.js 22+ 和 HyperFrames。逐字稿和动效脚本推荐用飞书审，
> L49: **给执行任务的 Agent：** SKILL.md 是流程入口。基础剪辑从 scripts/th 和剪辑命令开始；收到飞书或动效选择后，再读飞书审稿或暗黑科技风工程说明。用户已经指定的风格、审稿方式和已确认的切点直接沿用。

## 星数曲线

```mermaid
xychart-beta
    title "jinchenma94/jinchenma-ai-video-editing 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 79 --> 124
    line [82, 89, 101, 106, 113, 118, 121]
```

2026-12-06 82 → 2026-12-14 121（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `40e3162b93fd` · [字段定义](../../DATASET.md)*
