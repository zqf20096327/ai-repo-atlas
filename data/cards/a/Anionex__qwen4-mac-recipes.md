# Anionex/qwen4-mac-recipes

⭐ 51 · Metal · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Anionex/qwen4-mac-recipes) · 个人维护 · 中文 README

**在 Apple Silicon Mac 上运行与调优 Qwen4-35B-A3B 的推理配方**

面向 Apple Silicon Mac 用户的 Qwen4-35B-A3B 本地推理项目：提供混合精度 MLX 权重的下载/合并脚本、基于 Splash 引擎与 DFlash2 草稿模型的本地 API 服务启动脚本，以及从原版权重生成 OpenUncensored 编辑副本的流程（Hybrid MLX 与 GGUF 两种路径）。README 记录了 M5 Pro（16 核 GPU、48 GB 统一内存）上的速度与内存实测，支持 INT8/NVFP4 KV 缓存、1M 上下文、视觉输入与双路并发配置。需要 Python 3.11/3.12 环境，引擎构建需 macOS 26.4+ 与 Apple 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Hybrid MLX 权重与 GGUF 两种格式的下载/合并/编辑流程
- Splash 引擎本地 API 服务，支持文本与图片输入、INT8/NVFP4 KV、128K 至 1M 上下文
- OpenUncensored 副本仅需额外约 1.3 MB 的 edit.safetensors，原版权重保留不动
- 附 M5 Pro 48 GB 统一内存上的 prefill/decode 速度与内存峰值实测数据

## 适用场景

- 在没有独立 GPU 的 Mac 上本地部署 Qwen4-35B-A3B 并调优推理速度
- 通过本地 OpenAI 风格 API 在 Pi CLI 等客户端中调用该模型
- 基于原版权重制作去拒答的编辑副本并对照测试

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: 在 Apple 芯片 Mac 上运行 Qwen4-35B-A3B，支持文本和图片。正式发布的混合精度权重可从 ModelScope 或 Hugging Face 直接下载。使用 DFlash2 时另下草稿模型。下载与安装
> L183: ## 启动本地 API
> L284: Qwen4 的 10 个稀疏注意力层针对 NVFP4 主 KV 缓存做过训练。本实现将 K、V 每 16 个值编码为 E2M1，共享一个 E4M3 缩放因子，沿用 Splash 的索引缓存。vLLM 配方单独使用 FP8 索引。

## 星数曲线

```mermaid
xychart-beta
    title "Anionex/qwen4-mac-recipes 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 16 --> 54
    line [19, 40, 46, 48, 49, 51, 51]
```

2026-12-07 19 → 2026-12-18 51（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7680e48f24ec` · [字段定义](../../DATASET.md)*
