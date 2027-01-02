# marcin-titkin/lutcore

⭐ 24 · C++ · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/marcin-titkin/lutcore) · [官网](https://lutcore.titkin.com) · 个人维护

**在低功耗 CPU 上运行 20B–30B 三值 MoE 模型的 C++ 推理引擎**

面向 x86-64 AVX2+F16C 单通道内存 CPU（实测 Intel N100）的 C++20 本地推理引擎，加载 8.81 GiB/5.49 GiB 的三值 MoE GGUF 模型，零第三方运行时依赖；提供 --chat 交互与 --serve 模式，内置 PL/EN 离线 Web UI（BM25+RRF 混合 RAG，读取 PDF/DOCX/TXT/MD）与 OpenAI 兼容 API（chat/completions、embeddings、models、health），支持 Bearer API key 与 DNS-rebinding 防护。README 附作者基准测试、复现命令与验证脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ternary-Nemotron-30B-A3B 与 Maple-Preview-20B-A1B 两种三值 MoE 架构，自动按 GGUF 元数据分发
- 内置离线 Web UI（PL/EN）与 OpenAI 兼容 HTTP API，零第三方运行时依赖
- 零交换（zero-swap）加载器与 1-bit lm_head Sieve 采样，支持 temperature/top_k/top_p/min_p 等参数
- 内置 Qwen3-0.6B 1.58-bit 嵌入运行时与 GPT-2/Qwen2 字节级 BPE 分词器

## 适用场景

- 在没有 GPU 的迷你 PC 上本地运行 20B–30B 级别 LLM
- 离线部署带 PDF/DOCX 检索问答的本地 RAG 服务
- 为现有应用提供 OpenAI 兼容的本地推理 API 端点

## 场景标签

`RAG` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L7: Native C++20 `Vec-LUT 2b` inference engine for **`Ternary-Nemotron-3.5-Lightning-30B-A3B-GGUF`** (`8.81 GiB`, 100% R
> L13: > lutcore --serve
> L55: - **Zero-dependency HTTP server & offline Web UI (`--serve`)**: built-in local Web UI (src/web_ui.html embedded at 

## 星数曲线

```mermaid
xychart-beta
    title "marcin-titkin/lutcore 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 25
    line [8, 12, 14, 20, 22, 24, 24]
```

2026-12-26 8 → 2027-01-02 24（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6457da0a19e1` · [字段定义](../../DATASET.md)*
