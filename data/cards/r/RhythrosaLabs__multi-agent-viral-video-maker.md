# RhythrosaLabs/multi-agent-viral-video-maker

⭐ 14 · Python · 推送 2026-10-26 · [GitHub](https://github.com/RhythrosaLabs/multi-agent-viral-video-maker) · [官网](https://viral-video-maker.streamlit.app) · 个人维护

**多 Agent 流水线：从主题一键生成带配音配乐的 HD 长视频**

以 Python + Streamlit 构建的视频生产流水线：输入主题并选择风格后，由分工的 Agent 依次完成 Claude Sonnet 撰写脚本、Minimax Speech O2 配音、Luma Ray 2 逐场景生成视频片段、Google Lyria 生成背景音乐，再经 MoviePy 合成与混音，输出可下载的 MP4。支持 Documentary/Cinematic/Nature 等风格、四种画面比例、10-20 秒时长与随机镜头运动；视频与音乐生成经 Replicate 调用，配音与音乐混合为可选项，另提供在线演示站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 脚本（Claude）、配音（Minimax TTS）、视频（Luma Ray 2）、音乐（Google Lyria）四类 Agent 分工协作
- 经 Replicate 调用 Luma Ray 2 与 Google Lyria
- MoviePy 完成视频合成与可选配音/音乐混音
- 多种风格、画面比例（16:9/9:16/1:1/4:3）与 10-20 秒时长选项

## 适用场景

- 输入主题自动产出带旁白与配乐的短视频
- 批量制作不同风格与画面比例的社媒内容
- 单独导出 AI 生成的脚本文案

## 场景标签

`多智能体` `视频生成` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L14: A multi-agent video production pipeline. Enter a topic, configure the style, and let specialized AI agents handle e
> L18: - **Script Generation** — Claude Sonnet writes a structured, narrated script
> L42: - **Python + Streamlit** — web app and pipeline orchestration

## 星数曲线

```mermaid
xychart-beta
    title "RhythrosaLabs/multi-agent-viral-video-maker 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 15
    line [10, 14, 14]
```

2026-12-03 10 → 2027-01-01 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4cfc8cec565a` · [字段定义](../../DATASET.md)*
