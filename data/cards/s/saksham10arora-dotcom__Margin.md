# saksham10arora-dotcom/Margin

⭐ 80 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/saksham10arora-dotcom/Margin) · [官网](https://saksham.digital/margin) · 个人维护

**给在线课程学习者：边看视频边自动生成 Obsidian 学习笔记**

一款 Chrome 扩展加本地 sidecar 的组合：在 Udemy、Coursera、DeepLearning.AI、YouTube 等页面上伴学，随课件逐步构建抓取幻灯片，跟踪字幕或本地转写音频，课程结束后将笔记（摘要、公式、Mermaid 图、测验、闪卡、要点 80/20、可运行代码笔记本）写入 Obsidian vault。支持按优先级排列多个模型来源（免费 Gemini key、已有订阅、API key、本地模型），一个不可用时自动切换到下一个。运行需 Chrome/Edge/Brave/Arc 与 Python 3.11+；无字幕课程需额外安装 ffmpeg 与 whisper-cpp。更新需手动下载新 zip。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐帧检测屏幕变化抓取课件幻灯片，嵌入笔记对应位置
- 多模型优先级队列，忙碌/超限时自动切换下一个写笔记
- 课程代码提取到 Jupyter notebook 并在新 kernel 中执行
- 闪卡复习与一键导出 Anki

## 适用场景

- 看 Udemy/Coursera 课程时自动积累结构化学习笔记
- 对课程内容提问并跳转到对应视频时刻
- 把课程闪卡导入 Anki 做间隔重复
- 在任意网页文章上摘录笔记存入 Obsidian

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3: **Watch a lecture. Get the notes.** Margin sits beside the video on Udemy, Coursera,
> L67: - **Any model you have.** A free Gemini key, a subscription you already pay for
> L168:  the lecture tab ──slides, captions, audio──▶ sidecar (on your Mac, port 8766) ──▶ your model order

## 星数曲线

```mermaid
xychart-beta
    title "saksham10arora-dotcom/Margin 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-12-12", "2026-12-17"]
    y-axis "stars" 77 --> 84
    line [78, 82, 83, 82, 80, 80]
```

2026-11-18 78 → 2026-12-17 80（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `032ad68c09dc` · [字段定义](../../DATASET.md)*
