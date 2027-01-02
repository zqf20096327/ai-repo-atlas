# aosama/astronomical

⭐ 35 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**给 Mac 用户的本地 LLM 工作室：设内存上限跑超大 MoE 模型**

面向 Apple Silicon Mac 的开源本地 AI 应用，核心机制是让用户设定 RAM 上限：当 MoE 模型超出限额时，热专家驻留内存、其余专家从 SSD 按需流式读取，且不降低量化精度。附带 Document Canvas、Print & PDF 导出、FLUX.2 本地图像生成、Whisper 离线听写、Kokoro 语音朗读、YouTube/文档研究等功能，并在 127.0.0.1:6732 提供 OpenAI 与 Anthropic 兼容本地 API 供编码 agent 接入。数据全程留在本机。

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

- MoE 专家在 RAM 与 SSD 间流式分配，模型超出内存上限仍可运行
- 提供 OpenAI/Anthropic 兼容本地 API 与 astronomical CLI
- Observatory 面板实时查看每层专家的 RAM/SSD 分布与内存压力
- 本地图像生成（FLUX.2 Klein）、语音合成与离线听写

## 适用场景

- 在小内存 Mac 上私下运行大参数 MoE 模型
- 把本地模型接入 Claude Code/Codex 等编码 agent
- 本地生成 PDF、图文文档与语音朗读

## 场景标签

`AI 助手` `图像生成` `语音合成` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 
> L19: A mixture-of-experts model activates only a small subset of experts for each token. When a model is larger than the
> L81: Astronomical serves both the **OpenAI** and **Anthropic** local APIs at `http://127.0.0.1:6732/`—including chat wit

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 27 --> 36
    line [28, 29, 31, 32, 33, 34, 35, 35]
```

2026-12-03 28 → 2027-01-02 35（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a3c0be56a7d2` · [字段定义](../../DATASET.md)*
