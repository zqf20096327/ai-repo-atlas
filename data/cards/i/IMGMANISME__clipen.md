# IMGMANISME/clipen

⭐ 12 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/IMGMANISME/clipen) · [官网](https://www.npmjs.com/package/@clipen/clipen-cli) · 个人维护 · 中文 README

**让 Claude Code/Codex 在 Mac 本机剪辑视频，支持时间线审片注记**

面向 Mac（Apple silicon）用户的本地视频剪辑工作台：用户选择剪辑模板并交付素材，由已登录的 Claude Code 或 Codex 执行剪辑；观看时可在时间线上留下修改/删除/保留等注记，AI 逐条处理并回报。语音识别与视频处理在本机运行（语音模型约 3 GB、含 ffmpeg 与内置浏览器运行时），AI 调用需屏幕确认并使用用户自己的登录与套餐。通过 npx CLI 安装，提供 9 种模板、13 种中日文字体、手动微调与版本历史。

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

- 9 种内置剪辑模板（旅行 vlog、测评、开箱、短视频精华等）
- 时间线审片注记驱动 AI 逐条修改并回报结果
- 语音识别与视频处理本机运行，AI 调用前需屏幕确认
- 字幕/图形可手动微调，支持 ⌘Z 撤销与版本历史恢复

## 适用场景

- 把旅行、美食、开箱素材交给 AI 按模板剪成 vlog
- 剪完后在时间线上逐条留注记让 AI 修改
- 对 AI 结果不满意的小问题直接手动改字幕和图形

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Pick an editing template, hand over your footage, and Clipen edits the film with the Claude Code or Codex you alread
> L8: Leave notes on the timeline as you watch, and the AI follows them. Speech recognition and video processing run on yo
> L61: - A Mac with Apple silicon (M series)

## 星数曲线

```mermaid
xychart-beta
    title "IMGMANISME/clipen 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-13", "2026-12-15", "2026-12-19"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-05 10 → 2026-12-19 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e22d194ac514` · [字段定义](../../DATASET.md)*
