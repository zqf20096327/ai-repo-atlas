# aosama/astronomical

⭐ 34 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 组织维护

**为 Apple Silicon Mac 提供带内存上限的本地大模型工作台**

面向 Apple silicon Mac 的本地 AI 应用：用户设定 RAM 上限后运行超过内存容量的稀疏 MoE 语言与视觉模型，机制为把热点专家驻留内存、其余从 SSD 按需流式读取且不降低量化精度。内置聊天、多标签文档画布、Print & PDF 导出、FLUX.2 图像生成、Whisper 听写、YouTube 转录与研究功能；同时在本地提供 OpenAI 与 Anthropic 格式 API 供编码代理接入。模型按需下载、各自携带上游许可。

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

- 按 RAM 上限将 MoE 专家分层放置于统一内存与 SSD（astro_expert_cache）
- 本地提供 OpenAI 与 Anthropic 格式 API（127.0.0.1:6732），支持流式、工具、视觉、嵌入、语音
- Observatory 实时显示逐层 RAM/SSD 分布、内存压力与 token 速度
- 集成 Whisper 听写、Kokoro/Phonon 语音合成与 FLUX.2 Klein 本地图像生成

## 适用场景

- 在小内存 Mac 上私有运行超过物理内存余量的 MoE 大模型
- 通过本地 API 让 Claude Code/Codex/OpenCode 等编码代理使用本地模型
- 本地生成图像、导出 PDF/Word 文档并做文件与视频内容整理

## 场景标签

`图像生成` `语音合成` `语音识别` `多模态` · 领域:内容生成

## 证据(README 行号)

> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 
> L19: A mixture-of-experts model activates only a small subset of experts for each token. When a model is larger than the
> L118: - **Private by design:** Prompts, files, audio, and generated artwork never leave your Mac; the server binds stric

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 27 --> 35
    line [28, 29, 31, 32, 33, 34]
```

2026-11-27 28 → 2026-12-26 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `68839b4d590a` · [字段定义](../../DATASET.md)*
