# victoralcazardev/rx7900xtx-local-llm

⭐ 15 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/victoralcazardev/rx7900xtx-local-llm) · [官网](https://victoralcazar.com) · 个人维护

**单卡 RX 7900 XTX 跑本地 LLM 的配置、启动器与基准文档集**

针对单张 AMD Radeon RX 7900 XTX（24 GB, gfx1100）的本地 LLM 运行方案集合：提供经验证的 llama.cpp ROCm/HIP 配置、262K 长上下文档案（KV q8_0/q5_1 量化、MTP+n-gram 投机解码）、预编译 hip-kvmix 引擎二进制、Python 启动/校验脚本（仅标准库）以及可复现的基准数据与文档。限制：一次只服务一个引擎、占用几乎全部 24 GB 显存，明确不覆盖多卡、NVIDIA/CUDA、vLLM/Ollama。面向持有该型号显卡、想在本地跑大上下文 LLM 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡 24 GB 跑 262,144 token 原生上下文（KV q8_0/q5_1）
- 预编译 hip-kvmix 引擎构建（含自研混合 KV FlashAttention 补丁）
- Python 启动器与配置校验脚本（仅标准库，OpenAI 兼容端口 ：8080）
- MTP n=3 + n-gram 草稿器的吞吐数据与全套可复现基准文档

## 适用场景

- 在 RX 7900 XTX 上复现这套单卡长上下文本地推理配置
- 下载预编译 ROCm 引擎并用启动脚本一键起 llama-server
- 查阅 ROCm 与 Vulkan、各量化与功耗上限的实测对比数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **262K-context local LLMs on a single AMD Radeon RX 7900 XTX (24 GB, gfx1100)**: validated configs,
> L62: Requires **Python 3.11+** (`scripts/` use only the standard library) and the ROCm runtime.
> L99: python3 scripts/launch.py              # serve on http://127.0.0.1:8080 (OpenAI-compatible)

## 星数曲线

```mermaid
xychart-beta
    title "victoralcazardev/rx7900xtx-local-llm 星数(近 11 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-12-02", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 16
    line [4, 5, 4, 6, 11, 12, 14, 15, 14, 15, 15]
```

2026-11-01 4 → 2026-12-26 15（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `47ade3ac873b` · [字段定义](../../DATASET.md)*
