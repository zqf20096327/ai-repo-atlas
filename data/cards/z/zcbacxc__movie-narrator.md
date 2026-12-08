# zcbacxc/movie-narrator

⭐ 1,158 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/zcbacxc/movie-narrator) · 个人维护 · 中文 README

**一条命令生成带旁白字幕的电影解说视频**

Python 编写的电影解说视频生成工具：从片名出发，经 16 步流水线依次完成剧情资料核验（TMDB）、LLM 生成解说脚本、Edge-TTS 语音合成、字幕对齐与翻译、场景检测与片段匹配、BGM 混音、QA 门禁与最终视频渲染（1080p/4K）。支持多候选竞争择优、参考视频风格模仿、VLM 场景描述、CLI 与 Web UI 两种入口。默认 LLM 为本地 Ollama，也兼容任意 OpenAI 兼容 API；Edge-TTS 默认通道基于逆向接口，仅供个人非商用测试。以 AGPL-3.0-or-later 许可发布，PyPI 可装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 步流水线：脚本→语音→字幕→场景匹配→渲染，软步骤缺失依赖时自动降级
- LLM 兼容任意 OpenAI 兼容后端，默认本地 Ollama
- 多候选竞争（race）与参考视频风格模仿
- 输出含旁白音频、双语字幕、片段剪辑与最终 mp4

## 适用场景

- 为电影/影视剪辑账号批量产出解说视频
- 指定时长、风格与竖屏 9:16 格式生成短视频解说
- 为已有电影片段文件自动匹配解说片段并渲染成片

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L14: Movie Narrator is an open-source toolkit that automatically generates movie recap videos with narration, subtitles,
> L18: - 🎬 LLM-powered movie recap script generation
> L81: - **LLM**: Default uses local Ollama (`ollama serve` to start). Or configure remote LLM via `.env` file.

## 星数曲线

```mermaid
xychart-beta
    title "zcbacxc/movie-narrator 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1138 --> 1189
    line [1142, 1145, 1147, 1148, 1154, 1184, 1185, 1176, 1175, 1170, 1164, 1162, 1159, 1156, 1155, 1156, 1157, 1156, 1159, 1157, 1158, 1158]
```

2026-11-08 1,142 → 2026-12-08 1,158（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `0dc7c92c3e71` · [字段定义](../../DATASET.md)*
