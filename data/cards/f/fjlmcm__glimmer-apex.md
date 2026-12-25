# fjlmcm/glimmer-apex

⭐ 4 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/fjlmcm/glimmer-apex) · 个人维护

**面向 Muse Glimmer 1.5 30B 的 CUDA+Rust 推理引擎与基准套件**

零 Python/零 PyTorch 的 CUDA + Rust 推理引擎，针对 Meta Muse Glimmer 1.5 (30B) 提供 1M 物理上下文、Q8_32 量化 50 层 ViT 多模态、96 槽连续批处理与投机解码（DFlash-2 Draft Tree）。内核用 SWA 环形缓冲与 FP8 分页 KV 池替代连续 KV 缓存以降低显存占用。提供 OpenAI 兼容 API 与内置 Web UI，附带端到端验证与并发压测脚本，在 6 款 NVIDIA GPU 上给出实测数据。仅分发源码与基准工具，不含模型权重；以 Linux 单二进制或源码构建运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡 32GB RTX 5090 上运行全 1M 上下文与 50 层 ViT
- 96 槽连续批处理与零重预填充 Draft-Tree 切换
- OpenAI 兼容 API 与内置 Web UI（文本+图像）
- 附带 verify_e2e.py 与 stress_concurrency.py 验证脚本

## 适用场景

- 在消费级 NVIDIA GPU 上本地部署 Muse Glimmer 1.5 30B 推理服务
- 长上下文（1M token）文档问答与多模态 OCR 服务
- GPU 显存优化与推理内核的基准对比实验

## 场景标签

`推理引擎` `多模态` `文档问答` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L12: **`glimmer-apex`** is a zero-Python, zero-PyTorch, custom-rewritten **CUDA + Rust** inference engine and benchmark 
> L64:     Req["OpenAI API / Built-in Web UI<br/>(Text + Base64 Images + 4 Reasoning Tiers)"] --> Proto["protocol.rs<br/>S

## 星数曲线

```mermaid
xychart-beta
    title "fjlmcm/glimmer-apex 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0d2430e82a1f` · [字段定义](../../DATASET.md)*
