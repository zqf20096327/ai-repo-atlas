# aosama/astronomical

⭐ 34 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**给 Mac 用户在内存上限内本地运行大模型的工作室**

面向 Apple silicon Mac 的本地 AI 工作室应用：用户设定 RAM 上限后，MoE 模型超出部分的热门专家驻留内存、其余从 SSD 流式读取，不降低量化精度。应用内提供聊天、多标签文档画布、打印/PDF 导出、FLUX.2 图像生成、Kokoro/Phonon 语音朗读与 Whisper 本地听写；同时绑定 127.0.0.1 暴露 OpenAI 与 Anthropic 格式本地 API，可经 CLI 启动多种编码 agent。需 macOS 14+，以签名安装包分发，模型按需下载并携带各自上游许可。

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

- 设定 RAM 上限后 MoE 专家经 SSD 流式读取，不降量化精度
- 本地运行聊天、图像生成（FLUX.2 Klein/Qwen-Image）、TTS 与 Whisper 听写
- 绑定 loopback 提供 OpenAI 与 Anthropic 格式本地 API（含流式、工具、视觉、embeddings）
- Observatory 面板实时展示每层在内存与 SSD 间的分布

## 适用场景

- 在内存较小的 Mac 上本地运行更大的稀疏 MoE 模型
- 把本地模型接入 Claude Code/Codex 等编码 agent 使用
- 文档撰写、PDF 导出、图像生成与语音听写全流程本地完成
- 监控模型内存占用与 token 速度以调优内存上限

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 
> L81: Astronomical serves both the **OpenAI** and **Anthropic** local APIs at `http://127.0.0.1:6732/`—including chat wit
> L118: - **Private by design:** Prompts, files, audio, and generated artwork never leave your Mac; the server binds stric

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 7 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-28"]
    y-axis "stars" 27 --> 35
    line [28, 29, 31, 32, 33, 34, 34]
```

2026-11-29 28 → 2026-12-28 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `db5b9cd0458f` · [字段定义](../../DATASET.md)*
