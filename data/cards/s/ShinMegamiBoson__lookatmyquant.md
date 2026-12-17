# ShinMegamiBoson/lookatmyquant

⭐ 1,271 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**量化编译器与 Apple Silicon/CUDA/iOS 本地 LLM 运行时**

LookAtMyQuant 提供一个面向低比特量化的编译器，以 KL 散度衡量压缩每块权重的输出损伤并按字节预算分配码本，同时提供 MLX（Apple Silicon）、CUDA（NVIDIA）与 Swift（iOS/macOS）三套运行时。README 给出 DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Inkling-2-Mini 三组已发布模型的量化档位表、内存/磁盘占用与速度/评测数据，支持磁盘流式读取专家与 n-gram 表、投机解码与 4 档视觉编码器。以 Python 包形式安装（pip install -e），模型检查点发布在 Hugging Face，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 KL 散度最小化的量化编译器与三阶段字节分配器
- MLX/CUDA/Swift 三平台运行时与本地推理服务（/v1/chat/completions）
- 磁盘流式移动端切分（3.5 GB 峰值内存档）与共享 n-gram 表 FullTable 版
- 原生 MTP 3-bit 投机解码草稿头与 4 档量化视觉编码器

## 适用场景

- 在 Mac 或 NVIDIA GPU 上本地运行压缩后的量化模型
- 为移动设备生成低内存占用的磁盘流式模型切分
- 本地启动 OpenAI 兼容 API 服务进行推理与评测

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L26: Install with `python -m pip install -e .` on Apple Silicon or `python -m pip install -e '.[cuda]'` on NVIDIA. The s
> L42: The server lists models at `/v1/models`. Both streaming and non-streaming responses from `/v1/chat/completions` put

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 731 --> 1320
    line [780, 803, 813, 837, 970, 1060, 1099, 1152, 1248, 1271]
```

2026-12-06 780 → 2026-12-17 1,271（+491）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e1b60a3a76f1` · [字段定义](../../DATASET.md)*
