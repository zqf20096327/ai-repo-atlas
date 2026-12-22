# aktor-lab/Qwen4-TensorFold-FITQ

⭐ 82 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/aktor-lab/Qwen4-TensorFold-FITQ) · [官网](https://aktorlab.com) · 个人维护

**在 TensorFold 上运行 Qwen4 FITQ 量化模型的服务配方与配置集**

提供 Qwen/Qwen4-35B-A3B 的 FITQ（trellis）量化包（3.00–6.00 bpw）及配套的 TensorFold 固定版本服务配置，包含 FITQ-6 DFlash2 投机草稿器。安装脚本自动检测 Blackwell GPU、构建引擎并用 SHA-256 校验权重；start.sh 启动 OpenAI 兼容服务器，支持 FP8 KV cache、256K 上下文、prefix caching 与原生 vision。针对 RTX PRO 6000、DGX Spark、RTX 5090 等 NVIDIA Blackwell（sm_120/sm_121）及 Apple Silicon 提供预设，附验证脚本生成 receipt。需 Zig 0.17.0 + CUDA 13.x 构建。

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

- 五个 r4096 FITQ 量化包（3.00–6.00 bpw），直接从 Hugging Face 加载
- OpenAI 兼容服务器，FP8 KV cache、最高 262,144 上下文、原生 vision
- ./tools/verify.sh 生成 receipt.json 结构化验证结果
- ENGINE_PIN.json/AGENTS.md 提供供编码 agent 使用的机器可读配置

## 适用场景

- 在 Blackwell GPU 本地部署 Qwen4-35B-A3B 量化版推理服务
- 按显卡显存档位选择量化包与预设启动参数
- 用 verify 脚本核对本地推理服务的输出与基准一致性

## 场景标签

`模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Verified **FITQ (trellis) quantizations** (`3.00` to `6.00 bpw`) of **`Qwen/Qwen4-35B-A3B`**, served by pinned **`a
> L16: By equal co-authors **Lasse (`Maxrio9` / @lasse_ai)** and **Niklas Lenz (`Nipale-ai` / @niklaslenz_ai)**. Out of th
> L24: ./scripts/install.sh                  # detects Blackwell GPU, builds pinned TensorFold 3accfe344 + libtfgrammar.so

## 星数曲线

```mermaid
xychart-beta
    title "aktor-lab/Qwen4-TensorFold-FITQ 星数(近 9 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-20", "2026-12-22"]
    y-axis "stars" 0 --> 89
    line [3, 4, 8, 49, 73, 82, 81, 82, 82]
```

2026-12-06 3 → 2026-12-22 82（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `64f19e98814f` · [字段定义](../../DATASET.md)*
