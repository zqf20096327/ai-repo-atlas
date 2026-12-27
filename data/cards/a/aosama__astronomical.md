# aosama/astronomical

⭐ 34 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/aosama/astronomical) · [官网](https://getastronomical.com) · 组织维护

**Apple Silicon Mac 本地模型工作室：设内存上限即可运行超内存的稀疏模型**

面向 Apple silicon Mac 的开源 AI 应用：用户设定内存上限后可运行大于该上限的稀疏 MoE 模型，将活跃专家驻留内存、其余专家按需从 SSD 流式读取且不降低量化精度。功能包括并排 Document Canvas、PDF/打印输出、FLUX.2/Qwen-Image 本地图像生成、Whisper 本地语音听写、Kokoro/Phonon 朗读、YouTube 转录与整文件研读，并在 127.0.0.1 提供 OpenAI 与 Anthropic 兼容本地 API 供编码 agent 调用。需 macOS 14+ 与 M 系列芯片，模型按需下载且各有上游许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设定内存上限后，超出部分专家从 SSD 流式读取，不降低量化精度
- Observatory 面板实时显示每层在内存与 SSD 间的分布及内存压力
- 本地提供 OpenAI/Anthropic 兼容 API，可接入 claude/codex/copilot 等编码 agent
- 集成听写（Whisper）、图像生成（FLUX.2 Klein/Qwen-Image）与朗读（Kokoro/Phonon）

## 适用场景

- 在小内存 Mac 上私密运行大型 MoE 聊天模型
- 本地生成图像并把对话整理成可打印的 PDF/Word 文档
- 把本地模型作为 OpenAI/Anthropic 兼容端点接入编码工具
- 用语音听写和 YouTube 转录做本地资料研读与摘要

## 场景标签

`图像生成` `语音识别` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L81: Astronomical serves both the **OpenAI** and **Anthropic** local APIs at `http://127.0.0.1:6732/`—including chat wit
> L7: Free, open-source AI studio for Apple silicon Macs. Tell Astronomical how much memory it may use, pick a model, and 

## 星数曲线

```mermaid
xychart-beta
    title "aosama/astronomical 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-07", "2026-12-18", "2026-12-20", "2026-12-26", "2026-12-27"]
    y-axis "stars" 27 --> 35
    line [28, 29, 31, 32, 33, 34, 34]
```

2026-11-28 28 → 2026-12-27 34（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `989ef123216b` · [字段定义](../../DATASET.md)*
