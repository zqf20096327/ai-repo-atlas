# Code-Amadeus/Amadeus

⭐ 590 · Python · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Code-Amadeus/Amadeus) · 个人维护 · 中文 README

**给桌面用户的实时多模态语音 Agent，整合对话与任务执行**

Electron 桌面应用加本地 Host 后端，把实时语音对话、角色形象（字幕/口型/表情）与 Agent 任务执行合入同一界面。主控通过 DeepSeek 远端模型对话，本地 ASR/TTS（Qwen3-ASR、SenseVoice、GPT-SoVITS 流式合成）经分层安装档启用；任务委托给注册的 Work Provider，由 Host 统一管理权限、恢复、Artifact 与 AUIP AppSession。公共源码不含角色包与模型权重；Main Chat 不能直接调用 MCP 工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 可打断的实时语音链路：唤醒/ASR、二段端点、AEC/barge-in，打断覆盖 LLM、TTS 与播放
- Work Provider 委托机制：角色叙述与执行分离，Host 掌权限/状态/恢复
- T1–T4 分层安装档，T4 内嵌本地 GPT-SoVITS、Qwen3 ASR 与唤醒词
- AUIP 协议：Artifact 经短时限票据挂载为有界的 AppSession

## 适用场景

- 在桌面上与带形象、可打断的语音助手对话
- 把研究、编码、浏览任务委托给 Provider 并保留进度与接管控制
- 本地推理环境下离线运行语音合成与识别

## 场景标签

`语音 Agent` `多模态` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L20: Amadeus is a **real-time multimodal desktop agent** that brings voice, character presence, and Agent work into one 
> L81: |**Remote Main Chat and local voice**|DeepSeek V4 Flash Main Chat; Qwen3-ASR / SenseVoice; embedded GPT-SoVITS stre
> L160: Dependencies are grouped into four capability tiers. Start with the minimal T1

## 星数曲线

```mermaid
xychart-beta
    title "Code-Amadeus/Amadeus 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 453 --> 602
    line [471, 477, 483, 489, 491, 496, 465, 535, 544, 549, 552, 553, 555, 561, 564, 565, 567, 570, 572, 578, 585, 587, 588, 590, 590]
```

2026-10-28 471 → 2026-11-30 590（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fc5162a1f551` · [字段定义](../../DATASET.md)*
