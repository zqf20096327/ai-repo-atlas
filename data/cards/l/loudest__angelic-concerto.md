# loudest/angelic-concerto

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/loudest/angelic-concerto) · 个人维护

**自主 AI 编曲代理：从文本提示生成、渲染并母带处理交响乐**

面向音乐创作者与开发者的自主编排工具链：Maestro 代理经 LLM（Gemini/OpenAI/Anthropic/LM Studio/离线模式）从自然语言提示规划多乐章交响曲，使用 Sonatina Symphonic Orchestra 的 SFZ 工作室采样渲染，支持 16-200 人编制的声部分层 DSP 引擎（Rust/Go/C++20 三实现），并输出乐谱（MusicXML/PDF/MIDI）、母带音频与同步 Live-Score MP4 视频。流水线分 compose/sheet/render/mix/qc/video 六阶段；mix 阶段依赖 macOS 上的 ArtCraft SoundCraft。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言提示规划多乐章交响曲，支持 Gemini/OpenAI/Anthropic/LM Studio 及零密钥离线模式
- 747 个 SFZ 乐器、3,062 个立体声采样的多发音法管弦乐采样库
- Rust/Go/C++20 三个 ABI 一致的零依赖 DSP 后端与五级厅堂声学卷积
- 导出 MusicXML 4.0、PDF 乐谱与同步 Live-Score MP4 视频

## 适用场景

- 从一段文字描述自动生成完整交响乐作品
- 批量渲染乐谱、音频与可视化演奏视频
- 在无网络、无 API 密钥的离线环境下本地作曲

## 场景标签

 · 领域:音乐/AI 生成工具

## 证据(README 行号)

> L3: **An autonomous AI orchestration harness, Maestro agent, and compositional skill suite for generating realistic conc
> L11: - **Autonomous AI Maestro Agent:** Plans multi-movement symphonies from natural-language prompts via Gemini, OpenAI
> L48: angelic-concerto agent "5-minute nostalgic snow village symphony with grand piano and cello" \

## 星数曲线

```mermaid
xychart-beta
    title "loudest/angelic-concerto 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5d62aff295ed` · [字段定义](../../DATASET.md)*
