# aosama/astronomical

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**给 Mac 用户的本地 AI 工作室：内存超限时从 SSD 流式加载专家权重**

面向 Apple silicon Mac 的开源 AI 应用，用户设定内存上限后运行稀疏 MoE 模型：热专家驻留统一内存（astro_expert_cache），其余专家按需从 SSD 读取且不降低量化精度。提供并排文档画布、打印/PDF 导出、本地 FLUX.2 图像生成、Kokoro/Phonon 朗读与 Whisper 听写。需 macOS 14 以上与 M 系列芯片；模型按需下载，各自携带上游许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内存超限时 SSD 专家流式加载，不降低模型精度（Apache 2.0）
- 本地提供 OpenAI 与 Anthropic 兼容 API（127.0.0.1:6732），可对接编程 agent
- Observatory 面板实时显示逐层 RAM/SSD 分布与内存压力
- 集成文档画布、PDF 打印、图像生成、TTS 与 Whisper 听写

## 适用场景

- 在内存较小的 Mac 上私下运行 30B+ 级 MoE 模型
- 把本地模型接入 claude/codex/opencode 等编程 agent
- 本地完成文档起草、配图与打印导出
- 在电脑上做语音听写与文档朗读

## 场景标签

`图像生成` `语音合成` `语音识别` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 
> L81: Astronomical serves both the **OpenAI** and **Anthropic** local APIs at `http://127.0.0.1:6732/`—including chat wit

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-24"]
    y-axis "stars" 27 --> 34
    line [28, 29, 31, 32, 33, 33]
```

2026-11-25 28 → 2026-12-24 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `077cc026d404` · [字段定义](../../DATASET.md)*
