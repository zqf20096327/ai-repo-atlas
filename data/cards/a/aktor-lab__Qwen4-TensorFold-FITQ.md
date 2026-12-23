# aktor-lab/Qwen4-TensorFold-FITQ

⭐ 82 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ) · [官网](https://aktorlab.com) · 组织维护

**在 TensorFold 上服务 Qwen4 模型的经过验证的量化配方与配置**

提供 Qwen/Qwen4-35B-A3B 的 FITQ（trellis）量化包（3.00–6.00 bpw），由固定 commit 的 TensorFold 服务，附 FITQ-6 DFlash2 投机解码草稿模型。start.sh 一键启动 OpenAI 兼容服务器，含 FP8 KV 缓存、最高 256K 上下文、prefix caching 与视觉输入。面向 NVIDIA Blackwell（sm_120/sm_121）与 Apple Silicon 用户提供按硬件档位的预设与启动参数；install.sh 自动构建 pinned TensorFold 并以 SHA-256 校验权重。许可证为 Apache-20。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 5 个量化档位包，直接从 Hugging Face 下载加载
- OpenAI 兼容服务器，支持 FP8 KV 缓存与 256K 上下文
- 按硬件档位（RTX PRO 6000/DGX Spark/RTX 5090 等）给出预设与自动策略
- verify.sh 本地测速并生成可共享的结果卡片

## 适用场景

- 在 Blackwell 显卡或 DGX Spark 上本地部署并服务 Qwen4-35B-A3B
- 按显卡显存档位选择量化包与启动参数
- 用投机解码与 prefix caching 运行本地推理服务

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L14: Verified **FITQ (trellis) quantizations** (`3.00` to `6.00 bpw`) of **`Qwen/Qwen4-35B-A3B`**, served by pinned **`a
> L24: ./scripts/install.sh                  # detects Blackwell GPU, builds pinned TensorFold 3accfe344 + libtfgrammar.so
> L82: - **Build & verify:** Zig `0.17.0` + CUDA `13.x` + `libtfgrammar.so` (handled by `./scripts/install.sh`).

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-TensorFold-FITQ 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-23"]
    y-axis "stars" 0 --> 89
    line [3, 4, 8, 49, 73, 82, 81, 82, 82]
```

2026-12-06 3 → 2026-12-23 82（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `612d150f2f64` · [字段定义](../../DATASET.md)*
