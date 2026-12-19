# vox-serve/vox-serve

⭐ 82 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/vox-serve/vox-serve) · [官网](https://vox-serve.github.io/) · 组织维护

**为开发者提供 TTS/STS 语音模型的低延迟流式推理服务引擎**

VoxServe 是面向 SpeechLM（TTS/STS 模型）的推理服务系统，以 HTTP 服务形式暴露 /generate 等接口，支持流式音频输出，v2 引入 Rust 运行时与按紧急度空间 GPU 切分。模型以 Python 包形式组织，当前支持 Chatterbox、CosyVoice2/3、Qwen3-TTS、GLM-4-Voice 等 14 个模型；Rust 扩展不可用时回退到 Python 运行时，此时无需 Rust 工具链与 nvcc。附带网页 Playground 用于交互测试与日志查看，并提供 arXiv 论文与文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 14 个 TTS/STS 模型，每个模型为一个可扩展的 Python 包
- 双运行时：Rust 扩展运行时与回退的 Python 运行时
- 流式 HTTP 接口输出音频（curl -F streaming=true）
- 内置网页 Playground 管理服务器与实时查看日志

## 适用场景

- 为语音聊天机器人部署本地 TTS 推理服务
- 将 Qwen3-TTS 增量输入接入本地 LLM 实现实时语音对话
- 通过浏览器 UI 交互测试多个语音模型的合成效果

## 场景标签

`语音合成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L10: VoxServe delivers low-latency, high-throughput inference for Speech Language Models (SpeechLMs), including text-to-
> L36: `vox-serve` serves with a Rust runtime (the `vox_serve._rt` extension) and uses the Python runtime, which
> L78: Each model is one Python package (`vox_serve/model/<name>/`) that both runtimes serve; see

## 星数曲线

```mermaid
xychart-beta
    title "vox-serve/vox-serve 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 77 --> 83
    line [79, 78, 79, 80, 81, 82, 82]
```

2026-11-20 79 → 2026-12-19 82（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `48c142ccfeb4` · [字段定义](../../DATASET.md)*
