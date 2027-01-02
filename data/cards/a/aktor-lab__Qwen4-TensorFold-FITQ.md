# aktor-lab/Qwen4-TensorFold-FITQ

⭐ 85 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ) · [官网](https://aktorlab.com) · 组织维护

**Qwen4 模型在 TensorFold 上的 FITQ 量化部署配方与配置**

为 Qwen4-35B-A3B 模型提供 FITQ (trellis) 量化包（3.00–6.00 bpw），通过固定版本 pin 的 TensorFold 推理引擎以 OpenAI 兼容服务器形式运行，附带自定义 FITQ-6 DFlash2 投机解码 drafter。面向拥有 NVIDIA Blackwell GPU 或 Apple Silicon 的用户，提供按硬件档位（96GB/32GB/16GB 显卡、DGX Spark）的预设启动参数、SHA-256 校验的权重下载、FP8 KV 缓存与 256K 上下文配置，并以 JSON receipt 形式记录基准结果。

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

- 五个 FITQ 量化档位直接从 Hugging Face 下载并 SHA-256 验证
- 按硬件档位提供预设启动参数（rtx-pro-6000/dgx-spark/rtx-32gb/rtx-16gb）
- FITQ-6 DFlash2 投机解码 drafter 自动安装
- 三条命令完成安装、启动与本地速度验证

## 适用场景

- 在 Blackwell 显卡上本地部署 Qwen4-35B-A3B 量化模型
- 为 DGX Spark 或 RTX 5090 等硬件选择合适的量化档位与启动参数
- 用 verify.sh 生成本机推理速度报告卡

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: # Qwen4-35B-A3B · FITQ on TensorFold
> L14: Verified **FITQ (trellis) quantizations** (`3.00` to `6.00 bpw`) of **`Qwen/Qwen4-35B-A3B`**, served by pinned **`a
> L16: By equal co-authors **Lasse (`Maxrio9` / @lasse_ai)** and **Niklas Lenz (`Nipale-ai` / @niklaslenz_ai)**. Out of th

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-TensorFold-FITQ 星数(近 12 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 93
    line [3, 4, 8, 49, 73, 82, 81, 82, 83, 84, 85, 85]
```

2026-12-06 3 → 2027-01-02 85（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a4aefd9149e6` · [字段定义](../../DATASET.md)*
