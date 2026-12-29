# marcin-titkin/lutcore

⭐ 14 · C++ · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/marcin-titkin/lutcore) · [官网](https://lutcore.titkin.com) · 个人维护

**在 6W CPU 上运行 20B–30B 三值 MoE 模型的 C++ 推理引擎**

原生 C++20 Vec-LUT 2b 推理引擎，面向三值 MoE GGUF 模型（Ternary-Nemotron-3.5-Lightning-30B、deepgrove/maple-preview），针对带 AVX2+F16C 的单通道 DDR4 x86-64 CPU 优化，零第三方运行时依赖。内置 GPT-2/Qwen2 字节级 BPE 分词器，提供 CLI 交互聊天、prompt 评测、困惑度计算与持续运行计时模式，并开放 OpenAI 兼容 API 与离线 Web UI（标题所述）。提供 install.sh 一键安装与 make 构建。AGPL-3.0 许可，另有商业授权渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对 AVX2+F16C x86-64 CPU 的 Vec-LUT 2b 6-bit 查表内核
- 零第三方运行时依赖，读取 GGUF 并按 general.architecture 自动分发
- 内置 GPT-2/Qwen2 BPE 分词器与 --chat/--prompt/--eval-ppl 等 CLI 模式
- zero-swap 加载器：加载时驱逐原始 GGUF 页缓存，报告 VmSwap 0.0 MiB

## 适用场景

- 在无 GPU 的迷你主机/低功耗 CPU 上本地运行三值 MoE 模型
- 复现作者在 Intel N100 上的解码吞吐基准测试
- 通过 OpenAI 兼容 API 在本地接入模型服务

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: Native C++20 `Vec-LUT 2b` inference engine for ternary MoE models — **`Ternary-Nemotron-3.5-Lightning-30B-A3B-GGUF`*
> L54: - **Built-in GPT-2 / Qwen2 byte-level BPE tokenizer**: `--chat`, `--prompt`, `--prompt-file`, `--ctx`, `--eval-ppl`
> L61: ## Usage

## 星数曲线

```mermaid
xychart-beta
    title "marcin-titkin/lutcore 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 7 --> 15
    line [8, 12, 14, 14]
```

2026-12-26 8 → 2026-12-29 14（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `27db63a918f1` · [字段定义](../../DATASET.md)*
