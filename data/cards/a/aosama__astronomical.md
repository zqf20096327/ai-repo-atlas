# aosama/astronomical

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**面向 Mac 用户的本地 LLM 工作室：设 RAM 上限、SSD 流式跑大 MoE 模型**

Apache 2.0 的本地 AI 工作室，针对 Apple silicon Mac：用户设定内存上限，超出部分专家权重直接从 SSD 流式读取而不降低量化精度，并提供吞吐实测数据。功能包括并排 Document Canvas、FLUX.2 本地图像生成、Whisper 本地听写、Print & PDF 导出、YouTube 转录与整文档阅读，以及 Observatory 内存监控面板。要求 M 系列芯片与 macOS 14+，模型按需下载、随上游许可分发。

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

- MoE 专家 RAM+SSD 分层缓存，8 GB 内存上限可运行 33.2 GB 模型
- 本地提供 OpenAI 与 Anthropic 兼容 API（127.0.0.1:6732，含流式/工具/视觉/音频转录）
- FLUX.2 Klein 图像生成、Kokoro/Phonon 语音合成、Whisper 本地听写
- Observatory 面板实时显示每层权重在 RAM 与 SSD 间的分布

## 适用场景

- 在低内存 Mac 上隐私地运行更大的稀疏模型
- 本地生成图像、PDF 文档并做语音听写与朗读
- 把本地模型接入 Claude/Codex/OpenCode 等编码 agent

## 场景标签

`图像生成` `语音合成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 
> L19: A mixture-of-experts model activates only a small subset of experts for each token. When a model is larger than the
> L81: Astronomical serves both the **OpenAI** and **Anthropic** local APIs at `http://127.0.0.1:6732/`—including chat wit

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 27 --> 34
    line [28, 29, 31, 32, 33, 33]
```

2026-11-23 28 → 2026-12-22 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `094ca89be1dd` · [字段定义](../../DATASET.md)*
