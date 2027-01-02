# lutfur-rahman-build/ai-talking-head-reel-editor

⭐ 167 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/lutfur-rahman-build/ai-talking-head-reel-editor) · 个人维护

**面向卖家的 AI Agent 视频剪辑技能：口播素材转竖版带货短片**

以 SKILL.md 形式分发的 Claude Code 技能包：AI Agent 读取技能文件后，把一段原始口播或产品视频渲染为 1080×1920 竖版 MP4，包含与语音逐词对齐的金色字幕、B-roll、价格节拍、音效与配乐。采用单一 Kinetic Gold 风格，Bangla 字幕用 Baloo Da 2 字体以代码渲染保证拼写正确。渲染全程本地执行，首次运行需下载约 1 GB 语音/抠像模型，渲染需 Python 3.9+ 与 ffmpeg，用户需先批准预览静帧再出片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐词对齐的 Bangla/英文字幕，Bangla 用 Baloo Da 2 字体以代码渲染
- B-roll 优先用用户素材，无素材时按字幕生成配图并加缩放/平移动效
- 渲染前生成预览静帧供用户批准，Agent 被指示不编造价格电话等信息
- 免费版仅提供 Kinetic Gold 一种风格

## 适用场景

- 把口播产品视频剪成 Facebook/TikTok/Shorts 可发布的带货短片
- 给客户代剪竖版口播短片的自由职业者
- 不想手动打字幕的 Bangla/英语内容创作者

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L104: Read SKILL.md in this folder and follow it.
> L134: - Python 3.9+ and ffmpeg (setup guides above)
> L141: ├── SKILL.md              <- master skill file. Point your agent here.

## 星数曲线

```mermaid
xychart-beta
    title "lutfur-rahman-build/ai-talking-head-reel-editor 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b697065527bd` · [字段定义](../../DATASET.md)*
