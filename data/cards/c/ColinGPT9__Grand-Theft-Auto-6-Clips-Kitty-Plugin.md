# ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin

⭐ 69 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin) · 个人维护

**GTA 直播录像的 AI 精彩片段检测插件**

Clips Kitty 桌面应用的 GTA V/VI 亮点检测插件：读取直播 VOD 及其转录文本，结合画面与声音变化，识别追逐、任务胜利、角色扮演场景、搞笑对话等时刻并生成竖版片段。通过 Clips Kitty Marketplace 或手动从 GitHub 安装，运行依赖宿主应用 2.1.0 以上；复用宿主内已有的 Ollama 本地模型复核与建议台词，无网络访问，渲染与发布由宿主完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于转录文本与画面/声音变化检测精彩时刻，带前因与反应保留
- 复用 Clips Kitty 内置的 Ollama 本地模型复核与建议搞笑台词，无新下载
- 无网络访问，仅读取视频与转录，渲染发布由宿主应用负责
- 提供 min_score、max_highlights 等流水线设置与每次选取的报告

## 适用场景

- 把 GTA 直播 VOD 自动切出可发布的竖版短视频
- 分发到 Twitch、YouTube Shorts、TikTok 和 Instagram Reels 的片段工作流
- 在 Clips Kitty 中替换内置 Gaming 检测器以贴合 GTA 内容

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Finds the best moments in your GTA 6 (and GTA 5) streams and turns them into
> L53: - **AI model:** nothing extra. The plugin uses the local AI model you already

## 星数曲线

```mermaid
xychart-beta
    title "ColinGPT9/Grand-Theft-Auto-6-Clips-Kitty-Plugin 星数(近 16 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 0 --> 75
    line [3, 4, 6, 18, 32, 42, 46, 51, 56, 58, 63, 65, 67, 68, 69, 69]
```

2026-11-10 3 → 2026-12-06 69（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f312a2d854df` · [字段定义](../../DATASET.md)*
