# Scorp1o117/plinth

⭐ 228 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Scorp1o117/plinth) · [官网](https://plinth.sc117.org/) · 个人维护 · 中文 README

**Windows/Linux 本地 LLM 运行器：选模型自动配引擎并提供 OpenAI/Anthropic 兼容 API**

在本地 PC 运行大语言模型的桌面应用：读取模型文件头部元数据，与显存、内存和磁盘对比，在下载前给出能否运行的判定与版本建议；模型经 Hugging Face（默认 hf-mirror.com，ModelScope 可选）下载并做 SHA-256 校验。在 llama.cpp、Strata、PolyStrata、Basalt 四个引擎中按显卡建议其一，统一对外提供 OpenAI 与 Anthropic 兼容 API，客户端换模型无需改地址。仅支持 Windows 10/11 x64 与 Linux x86_64（glibc≥2.39），无 macOS 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载前读取 GGUF 等文件头，比对显存/内存/磁盘给出可运行判定
- 四个引擎（llama.cpp/Strata/PolyStrata/Basalt）按显卡建议并可切换
- 统一本地端点提供 OpenAI 与 Anthropic 兼容 API，换模型地址不变
- SHA-256 校验、断点续传、每模型多命名配置文件

## 适用场景

- 在自家 PC 上跑本地模型并接入 Cherry Studio、Open WebUI、Cline 等客户端
- 下载大模型前先确认显存和磁盘够不够
- 在多个引擎间切换对比同一模型的性能

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Plinth runs large language models on your own PC, and keeps them steady.** Pick one and it tells you whether it wi
> L27: Your apps connect to plinth, not to a model. Load a different model and the address stays the same, so there is not
> L87: |llama.cpp|GGUF as it is|Any, or none: CUDA, Vulkan or processor|

## 星数曲线

```mermaid
xychart-beta
    title "Scorp1o117/plinth 星数(近 16 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18 --> 247
    line [37, 64, 81, 100, 124, 136, 153, 163, 168, 176, 186, 194, 205, 214, 222, 228]
```

2026-12-10 37 → 2026-12-26 228（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a8889aa77275` · [字段定义](../../DATASET.md)*
