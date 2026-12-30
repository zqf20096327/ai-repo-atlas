# NikaidouYui/livesub-agent

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/NikaidouYui/livesub-agent) · 个人维护 · 中文 README

**日语演唱会双语多轨 ASS 字幕的全自动 AI 制作工作流**

面向日语及英日混唱演唱会视频的字幕制作工具链：将 MKV/MP4/FLAC 交给支持原生音频输入的 AI Agent 后，自动完成联网建档、双语歌词抓取、Gemini Transcribe 1 滑窗转录与三级盲区兜底、日语读音字级预对齐、L1/L2 复调拆轨、MC 精翻、17 项格式门禁与 MMS_FA 音素级 CTC 独立审计，最终导出 1080p 多轨 ASS。可选本地人声分离与 CTC 审计需另行配置 GPU 环境，无 GPU 时可跳过相关步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini Transcribe 1 混合转录与三级渐进盲区兜底（云端补跑/本地分离/Faster-Whisper）
- pykakasi 读音归一 + Viterbi DP 的日语字级防漂移对齐
- 17 项格式硬门禁 + MMS_FA 音素级 CTC 强制对齐独立审计
- AGENTS.md 单一路由总纲与 6 个全平台 Agent Skills

## 适用场景

- 为演唱会视频批量生成中日双语多轨 ASS 字幕
- 在免费层级 API 下跑通 2-3 小时整场演唱会的转录流程
- 对已有字幕文件执行格式门禁与音素级时间轴审计

## 场景标签

`工作流自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L3: 一套**基于 Gemini 生态**打造的**全平台（Windows / macOS / Linux）日语与英日混唱演唱会（Live）全自动多轨双语字幕制作工作流与工具链**。
> L6: **联网建档与 Setlist 整理 → 双语 LRC 歌词抓取 → Gemini Transcribe 1 混合转录与三级盲区兜底 → 日语读音字级防漂移预对齐 → L1/L2 复调和声本地直听拆轨 → 100% MC 手工精翻与
> L21: > **零门槛起步**：即使没有独立显卡，也可以用**纯云端 Gemini 模式**（仅需 Python 3.10+、`ffmpeg` 和 `GEMINI_API_KEY`）在任意一台笔记本上完整跑通全流程！

## 星数曲线

```mermaid
xychart-beta
    title "NikaidouYui/livesub-agent 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0a4c634aaff1` · [字段定义](../../DATASET.md)*
