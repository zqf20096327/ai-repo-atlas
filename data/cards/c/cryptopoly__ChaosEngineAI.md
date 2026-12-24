# cryptopoly/ChaosEngineAI

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/cryptopoly/ChaosEngineAI) · [官网](https://chaosengineai.com) · 个人维护

**本地 AI 工作站：运行、服务、评测开源模型并生成图像视频**

面向本地运行开源权重模型的桌面控制台，用 Tauri + React 外壳搭配 Python 后端驱动 llama.cpp、Apple MLX 与可选 vLLM。功能覆盖模型查找下载、HF 转换 MLX、OpenAI 兼容 API 服务、文本/语音聊天、图像与视频生成、语音转写、吞吐/困惑度/准确率基准测试，并内置 KV 缓存压缩（TriAttention/TurboQuant）与 DFlash/DDTree 等投机解码。提供 macOS/Linux/Windows 安装包，README 声明项目处于活跃开发中、版本间可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 兼容本地服务器与远程 provider 回退，含 Continue.dev/Cursor 等集成片段
- 投机解码（DFlash/DDTree/MTPLX/TensorFold）与 KV 缓存压缩策略
- 图像/视频/语音全本地生成与转写（LTX、Wan、FLUX、Stable Diffusion 等）
- 按硬件显示 Fits/Tight/Won't fit 匹配与推荐设置

## 适用场景

- 在 Apple Silicon 或本地机器上运行和对比多个开源 LLM
- 通过本地 OpenAI 兼容 API 给其他工具提供模型服务
- 本地生成图像和视频并管理输出
- 对模型做吞吐量与困惑度基准测试

## 场景标签

`模型评测` `图像生成` `视频生成` `语音识别` · 领域:评测与运维

## 证据(README 行号)

> L21: ChaosEngineAI is a desktop control plane for running large language models locally. It pairs a fast Tauri + React s
> L42: - 🚀 **Server** mode exposing an OpenAI-compatible REST API for your other tools
> L90: - `llama.cpp` GGUF, Apple MLX, optional vLLM, plus remote OpenAI-compatible providers as fallbacks

## 星数曲线

```mermaid
xychart-beta
    title "cryptopoly/ChaosEngineAI 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-25 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `47ec87f89e80` · [字段定义](../../DATASET.md)*
