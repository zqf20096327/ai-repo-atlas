# AhsanAyaz/ossclip

⭐ 64 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/AhsanAyaz/ossclip) · [官网](https://ahsanayaz.github.io/ossclip/) · 个人维护

**本地优先 CLI：把口播视频自动剪成带字幕与图形成品短片**

一个本地优先的命令行视频制作工具，输入口播素材后自动切除静默与填充词、生成按词对齐的字幕、按人脸测量结果取景，并可由 LLM 规划代码渲染的屏幕图形（标题卡、数据卡、图表、终端与聊天模拟）。转写用本地 whisper.cpp，渲染用本地 Remotion，网络调用仅限 LLM 规划（自有 API key 或 Claude Code 订阅）与可选的 publish 上传。预 1.0 状态，长视频单片段截取为最新且实测较少的部分，多片段输出未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 九种 Zod 类型校验的场景组件，LLM 规划结果先过 schema 再渲染
- 转写与渲染全本地（whisper.cpp + Remotion），仅 LLM 规划需网络
- 内置直操编辑器（ossclip edit）支持时间线剪辑、标记恢复与逐元素隐藏
- 支持非英语素材与 RTL 字幕布局，可自选 whisper GGML 模型

## 适用场景

- 把已粗剪的口播素材自动加工成竖屏短片
- 给教程/播客片段生成按词高亮的动态字幕
- 在内容中自动叠加数据卡、图表等屏幕图形
- 对已产出视频做时间线微调与局部恢复

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: **A local-first CLI that turns a talking-head take into a finished short.** It cuts silence and filler words, write
> L32: Setup also offers to save an LLM key for `--produce` (the graphics planner): a logged-in Google Antigravity (`agy`)

## 星数曲线

```mermaid
xychart-beta
    title "AhsanAyaz/ossclip 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-23", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 55 --> 65
    line [56, 57, 58, 59, 60, 61, 60, 63, 64, 64]
```

2026-11-07 56 → 2026-12-07 64（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a9cde650bd2f` · [字段定义](../../DATASET.md)*
