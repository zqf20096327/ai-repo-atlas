# dingguoliang8-eng/TalkAlive

⭐ 21 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/dingguoliang8-eng/TalkAlive) · [官网](https://dingguoliang8-eng.github.io/TalkAlive/) · 个人维护 · 中文 README

**面向开发者的实时 WebRTC 数字人运行时，实现口型同步与情绪编排**

Apache-2.0 许可的模块化实时交互数字人引擎，解耦低延迟 WebRTC 口型同步流、LLM 驱动的 [emo:*] 情绪编排和 6 个可插拔模块槽（ASR/LLM/TTS/LipSync/知识/工具）。提供 60 秒零 GPU 的 mock 模式快速启动（CPU 即可运行完整 Web 控制台），可切换到 NVIDIA GPU 流式部署，仓库不捆绑模型权重，通过脚本下载并明示上游许可条款。支持中英双语 UI 与语音。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 状态无缝情绪编排（BT.709 矩阵 + 10 帧 seamlock 过渡）
- 5 种口型同步后端统一运行时：mock/musetalk-1.5/wav2lip-256/wav2lip-384/quicktalk
- 端到端流式打断（取消 LLM 流、清空 PCM 队列、回到 idle）
- 60 秒零 GPU 快速启动，无需 API key 即可本地彩排

## 适用场景

- 搭建基于公司文档的 AI 客服数字人
- 展会大屏与互动问答的数字讲解员
- 7x24 直播与虚拟主持人
- 为自定义 Agent 提供具身前端

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L16: **TalkAlive** is an **Apache-2.0** modular real-time interactive digital human engine that cleanly decouples **low-
> L56: - 🧩 **6 Explicit-Allowlist Pluggable Slots**: Swap ASR, LLM, TTS, LipSync, Knowledge, and Tools independently with 
> L148: |**Embodied Frontend for Custom Agents**|`mock` (dev) → `MuseTalk 1.5` (prod)|Develop on a laptop without a GPU, d

## 星数曲线

```mermaid
xychart-beta
    title "dingguoliang8-eng/TalkAlive 星数(近 9 点)"
    x-axis ["2026-12-05", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 19
    line [3, 7, 9, 10, 11, 12, 14, 18, 18]
```

2026-12-05 3 → 2027-01-02 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `9cd499bce1be` · [字段定义](../../DATASET.md)*
