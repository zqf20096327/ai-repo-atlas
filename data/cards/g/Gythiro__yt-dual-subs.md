# Gythiro/yt-dual-subs

⭐ 110 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Gythiro/yt-dual-subs) · [官网](https://gythiro.github.io/yt-dual-subs/) · 个人维护 · 中文 README

**给 YouTube 观看者提供原声+译文的双语字幕浏览器扩展**

Manifest V3 浏览器扩展，读取 YouTube 视频的真实字幕轨（timedtext 接口），翻译后与原文一起渲染在单个可拖拽、可自定义样式的覆盖层中。默认使用 YouTube 整轨翻译或 Google 免费接口（含碎句重组为整句的回退路径），也可自备 API key 接入 14 家翻译服务商；支持 50 种翻译语言、朗读译文、TL;DR 与时间戳章节摘要、SRT 导出。无分析、无追踪、无账号；限制：仅支持 www.youtube.com 的观看页与 Shorts，需视频带真实字幕轨，依赖 YouTube 当前接口行为。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 timedtext 字幕轨并按句对齐渲染双语覆盖层
- 自备 key 时接入 14 家翻译服务商，key 仅存本机
- 支持按句朗读译文、视频摘要章节与 SRT 双语导出
- 接口 44 种语言，无分析无追踪无账号

## 适用场景

- 看英文 YouTube 视频时对照母语字幕学语言
- 为带字幕的视频导出原文/译文/双语 SRT 文件
- 用自己的模型 API key 获取整句翻译与视频摘要

## 场景标签

 · 领域:语言学习/浏览器工具

## 证据(README 行号)

> L16:  A clean‑room, source‑available Manifest V3 extension. It reads the video's real caption track, translates it, and 
> L34: - **Or bring your own API key** — fourteen providers, including DeepSeek, Gemini, DeepL, Alibaba Cloud Model Studio

## 星数曲线

```mermaid
xychart-beta
    title "Gythiro/yt-dual-subs 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 109 --> 111
    line [110, 110]
```

2026-12-31 110 → 2027-01-02 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0e315c2bb70b` · [字段定义](../../DATASET.md)*
