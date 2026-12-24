# ShinMegamiBoson/lookatmyquant

⭐ 1,503 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ShinMegamiBoson/lookatmyquant) · [官网](https://lookatmyquant.com) · 个人维护

**量化编译器与 Apple Silicon/CUDA/iOS 推理运行时，面向本地部署 LLM**

提供量化编译器与多平台运行时：编译器以 KL 散度衡量压缩损失并按大小预算分配编码，支持 trellis 量化、推测解码、KV 缓存与磁盘流式加载。发布 Mistral、DeepSeek、Qwen 等系列量化模型构建（Hugging Face 托管），提供 lamq CLI（generate/run/bench/serve）与 OpenAI 兼容服务端点。通过 pip 可编辑安装，Apple Silicon 用 MLX 路径、NVIDIA 用 CUDA 路径；各构建按可用内存分档并给出实测速度与内存占用表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 KL 散度最小化的逐层量化编译，支持低于 2.5 bit 权重的校准分配
- Apple Silicon（MLX）与 NVIDIA（CUDA）双运行时，Swift 支持 iOS/macOS
- 磁盘流式专家加载与共享 n-gram 事实表的 Compact/FullTable 两种发行
- lamq serve 提供 OpenAI 兼容端点，支持推理分离、前缀缓存与图像输入

## 适用场景

- 在 Mac 上按内存预算选择量化档位本地运行大模型
- 在单张 24GB 显卡上全量驻留运行 95B 级 MoE 模型
- 将模型拆分到手机内存级别做移动端推理
- 本地架设 OpenAI 兼容 API 服务

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: LookAtMyQuant is a quantization compiler and multi-platform runtime for Apple Silicon (MLX), NVIDIA GPUs (CUDA), and
> L50: Install with `python -m pip install -e .` on Apple Silicon or `python -m pip install -e '.[cuda]'` on NVIDIA. The s

## 星数曲线

```mermaid
xychart-beta
    title "ShinMegamiBoson/lookatmyquant 星数(近 17 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 708 --> 1575
    line [780, 803, 813, 837, 970, 1060, 1099, 1152, 1248, 1271, 1356, 1396, 1422, 1453, 1476, 1494, 1503]
```

2026-12-06 780 → 2026-12-24 1,503（+723）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5da4eefea6de` · [字段定义](../../DATASET.md)*
