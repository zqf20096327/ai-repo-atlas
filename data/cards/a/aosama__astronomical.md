# aosama/astronomical

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 个人维护

**给 Apple Silicon Mac 用户的本地 AI 工作室：按内存上限运行大模型**

面向 Apple Silicon Mac 的开源本地 AI 应用：用户设定 RAM 上限后，超出部分的 MoE 专家权重从 SSD 按需流式读取，不降低量化精度。内置聊天、多标签文档画布、Print & PDF 导出、FLUX.2/Qwen-Image 本地生图、Whisper 本地语音听写与 Kokoro/Phonon 朗读。通过菜单栏安装 CLI 后，可在 127.0.0.1:6732 提供兼容 OpenAI 与 Anthropic 的本地 API，供 claude/codex/opencode/copilot 等 coding agent 调用。需 macOS 14+，以签名 dmg 安装，模型按需下载、各自带上游许可。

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

- 设定内存上限后 MoE 专家权重从 SSD 流式读取，不降低量化精度
- 本地运行聊天、生图（FLUX.2 Klein/Qwen-Image）、听写（Whisper）与朗读（Kokoro/Phonon）
- 在 127.0.0.1:6732 提供 OpenAI 与 Anthropic 兼容本地 API，可启动多种 coding agent
- Observatory 面板实时展示逐层 RAM 与 SSD 的专家分布

## 适用场景

- 在 8–16 GB 内存余量的 Mac 上私有运行更大参数量的 MoE 模型
- 在本地完成文档排版、PDF/Word 导出与配图生成
- 用本地模型驱动 claude/codex/opencode 等 coding agent
- 处理 YouTube 字幕与 PDF/Word 附件做摘要和简报

## 场景标签

`编码 Agent` `语音识别` `推理引擎` · 领域:编码与开发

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `be238ba53428` · [字段定义](../../DATASET.md)*
