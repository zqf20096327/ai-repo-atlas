# native-bond-lab/Jev-Interaction

⭐ 239 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/native-bond-lab/Jev-Interaction) · [官网](https://pupunpu-jev-interaction.hf.space/) · 组织维护 · 中文 README

**全双工语音交互引擎：用自然语言决策控制话轮转换**

一个基于 Jev 判断模型的全双工语音交互引擎：级联架构连接语音识别、Jev 决策、任意语言模型与语音合成，将"谁等、谁让、是否插话"等话轮转换时刻写成可读的自然语言选择题，由 Jev 在数十毫秒内给出概率并映射为动作。定位为应用实验室从真实通话产品中开源的引擎，区分自身与传统级联及端到端双工模型（Moshi、GPT-4o Realtime、Gemini Live）。通过 PyPI、源码脚本或 Docker 安装，提供 Web 配置页、Python API 与面向 Claude Code/Codex/DeepSeek Harness 的插件，未在任何基准或用户数据上训练。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 话轮转换决策为自然语言问题+概率+策略，可读改并可在录音上重放
- 级联架构：任意语言模型、任意合成器与声音可替换
- 自动判断通话节奏（normal/listening/narrating/eager）并随对话切换
- 提供 companion/support/tutor/interviewer 等任务画像与中文画像

## 适用场景

- 构建客服或陪伴类全双工语音 Agent
- 在 coding agent 会话中以语音下达后台任务并获完成通知
- 按产品或人设定制话轮转换策略并在真实录音上验证

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **System-One-controlled full-duplex voice interaction.** Turn-taking as decisions you write — not a model you train.
> L27: **Full duplex from a cascade.** Speech recognition → Jev's decisions → any language model → any speech synthesis. T
> L54: pip install "jev-interaction[server]"     # add ,sound for the sound model and ,voiceprint for the caller's voicepr

## 星数曲线

```mermaid
xychart-beta
    title "native-bond-lab/Jev-Interaction 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 34 --> 257
    line [52, 57, 70, 76, 79, 95, 127, 147, 171, 184, 195, 196, 205, 213, 216, 221, 222, 223, 228, 233, 234, 235, 236, 238, 239]
```

2026-11-18 52 → 2026-12-17 239（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0b41548badcb` · [字段定义](../../DATASET.md)*
