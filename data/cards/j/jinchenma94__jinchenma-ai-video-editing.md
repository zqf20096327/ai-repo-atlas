# jinchenma94/jinchenma-ai-video-editing

⭐ 89 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/jinchenma94/jinchenma-ai-video-editing) · 个人维护

**给 AI Agent 用的中文口播视频剪辑 Skill，产出字幕版或动效成片**

以 Agent Skill 形式分发的本地视频剪辑流程：Agent 从 SKILL.md 入口执行，先用 mlx-whisper 把中文口播转成逐字稿，用户以删除线方式审稿后，脚本按审定稿剪切原声、调整停顿并用 FFmpeg 烧录字幕；暗黑科技风路径另用 Node.js 与 HyperFrames 按口播内容挑选 MG 动画、渲染字卡与音效。审稿支持飞书文档或本地 Markdown 两种方式，附《月有圆缺》公开示例可直接试跑。基础流程需 uv 与 Python 3.12，动效渲染依赖本地浏览器资源下载。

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

- mlx-whisper 本地中文转写与字幕对齐，首次转写下载 whisper-large-v3-turbo 模型
- 逐字稿删除线审稿机制：划掉即剪、恢复即留，错别字修正同步到字幕
- 暗黑科技风含 34 类动效画面组件与 28 种动作音效，参数可替换
- 九种画面组件分三组（画布人物/人像叠加/全屏图解），支持 macOS Vision 抠像

## 适用场景

- 把中文口播原片交给 Agent，剪出纯字幕成片
- 用自有画面和数据把口播做成带 MG 动画的科普短片
- 重录口播后让 Agent 标出需替换的句子并按审定稿重剪

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: 这是一个给 AI Agent 用的本地中文口播剪辑 Skill。把原片交给 Agent，说「帮我剪个视频」，它会先把口播转成逐字稿。你划掉重录的句子，它按审定稿剪原声、调停顿、加字幕。选 **纯字幕** 就可以在确认粗剪后导出；选 
> L5: **先看设备。** 完整剪辑流程已在 Apple 芯片 Mac 上验证。基础剪辑用 uv、MLX Whisper 和 FFmpeg；暗黑科技风另外用 Node.js 22+ 和 HyperFrames。逐字稿和动效脚本推荐用飞书审，
> L34: |安装和调用 Skill|支持本地文件与终端的 Agent|安装整个仓库。Agent 从根目录的 SKILL.md 开始执行。|

## 星数曲线

```mermaid
xychart-beta
    title "jinchenma94/jinchenma-ai-video-editing 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 81 --> 90
    line [82, 89]
```

2026-12-06 82 → 2026-12-07 89（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `0b49fb549e3d` · [字段定义](../../DATASET.md)*
