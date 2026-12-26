# lucca3447/OpenAmadeus

⭐ 19 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/lucca3447/OpenAmadeus) · [官网](https://www.openamadeus.tech/) · 个人维护

**本地优先的桌面 AI 伴生应用，复刻牧濑红莉栖多模态语音/视觉助手**

开源、非商业的《命运石之门0》同人项目，将 Amadeus 系统以桌面应用形式运行：三个隔离人格（记忆、会话、情感连续性独立），支持 Character Cards V2/V3 导入导出。核心机制包括基于 sqlite-vec 的单文件 ACID 记忆（WAL+FTS5+384 维嵌入）、PAD+Rapport 连续情感状态、四层 60FPS 行为化 Avatar Studio（Living 2.5D/Live2D/3D VRM）、88 种格式文档摄入、4 段语音级联（Qwen3-TTS/Kokoro/Edge-TTS）与审批门控的 MCP 工具。仓库与安装包不含版权素材与专有 Live2D 二进制，默认使用程序化全息形象，角色资产需自行导入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 sqlite-vec ACID 记忆：WAL+FTS5+384 维 ONNXMiniLM_L6_V2 嵌入，支持热备份恢复
- 三个隔离人格与 Character Cards V2/V3（.png/.charx）无损往返导入导出
- 四层 60FPS 行为引擎：PAD+Rapport 混合、生理眼球控制（扫视/VOR/眨眼）、Speech-to-Face 口型级联
- 4 段语音级联自动故障转移：Qwen3-TTS 1.7B / Kokoro ONNX / Edge-TTS / Web Speech API，配 Silero VAD 与 faster-whisper STT

## 适用场景

- 在本地桌面运行一个有持续记忆和情感状态的语音/视觉 AI 伴生角色
- 导入自备 Live2D 模型或 .vrm 虚拟形象驱动 2.5D/3D 舞台
- 通过屏幕/摄像头/文档感知让助手读取本地内容并用 MCP 工具执行操作
- 低配笔记本（无独显）用免费云端 LLM 或离线模拟器开箱即用

## 场景标签

`AI 助手` `RAG` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L19: > **An open-source, non-commercial *Steins;Gate 0* fan tribute** that brings the **Amadeus System** to your desktop
> L106: - **Unified LLM Connection Registry:** Official `openai` + `google-genai` 2-codec adapter, priority-ordered connec

## 星数曲线

```mermaid
xychart-beta
    title "lucca3447/OpenAmadeus 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 20
    line [4, 3, 6, 7, 10, 11, 14, 15, 17, 18, 19, 19]
```

2026-11-02 4 → 2026-12-26 19（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `414534fcbf6b` · [字段定义](../../DATASET.md)*
