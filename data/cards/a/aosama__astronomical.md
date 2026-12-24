# aosama/astronomical

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**给 Mac 用户的本地 AI 工作室：内存受限也能跑大模型**

面向 Apple silicon Mac 的本地 AI 应用：用户设定内存上限后，MoE 模型超出部分的热门专家保留在 RAM，其余从 SSD 按需读取，不降低模型精度。功能包括对话、多标签 Document Canvas、Print & PDF 导出、FLUX.2/Qwen-Image 本地生图、Whisper 本地语音输入、Kokoro 语音朗读、YouTube 转录与 PDF/Word 整文件读取。提供 OpenAI 与 Anthropic 兼容的 127.0.0.1:6732 本地 API 与 astronomical CLI，可直接启动 claude/codex 等编码代理。要求 M 系列芯片与 macOS 14+，模型按需下载且各带上游许可。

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

- 设定内存上限后 MoE 专家从 SSD 流式读取，8 GB 上限运行 33.2 GB 模型
- 本地提供 OpenAI 与 Anthropic 兼容 API（含流式、工具、视觉、语音转录）
- 内置本地生图（FLUX.2 Klein、Qwen-Image）、TTS（Kokoro/Phonon）与 Whisper 听写
- Observatory 面板实时展示每层 RAM/SSD 分布、token 速度与内存压力

## 适用场景

- 在小内存 Mac 上本地运行大参数 MoE 模型
- 把本地模型接入 claude/codex/opencode 等编码代理
- 本地生成文档、PDF 排版与图像
- 对 YouTube 视频和 PDF 做本地摘要与简报

## 场景标签

`语音合成` `语音识别` `多模态` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 
> L19: A mixture-of-experts model activates only a small subset of experts for each token. When a model is larger than the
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a74df37a2627` · [字段定义](../../DATASET.md)*
