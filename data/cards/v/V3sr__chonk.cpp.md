# V3sr/chonk.cpp

⭐ 392 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/V3sr/chonk.cpp) · [官网](https://huggingface.co/collections/V3sr/chonkcpp-verified-single-gpu-moe-packs-6b2c3c4862fe30a887bae8be) · 个人维护

**单卡运行 95B-560B MoE GGUF 模型的稀疏推理引擎**

面向单张 NVIDIA GPU 的稀疏 MoE 推理引擎，通过 RAM 或 NVMe 卸载在 64GB 级内存机器上运行 95B 到 560B 的 GGUF 模型。提供 Windows/Linux 安装脚本、`chonk run` 预设命令加载指定模型权重、OpenAI 兼容 API（端口 8080），以及 `chonk connect` 一键接入 Claude Code、Cursor、OpenClaw 等客户端；支持推测解码与 CPK4 快速加载。基于对 llama.cpp 基线 commit 打补丁构建，也可源码编译；附基准测试与方法论文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 GPU 运行 95B-560B MoE GGUF 模型，支持 RAM/NVMe 卸载
- OpenAI 兼容 API（127.0.0.1:8080/v1）
- chonk connect 一键接入 Claude Code / Cursor / OpenClaw
- 支持推测解码（DFly2.1、MTP-2）与 DSpark 可选组件

## 适用场景

- 在单张 RTX 3090/5090 上本地运行大参数 MoE 模型
- 为本地编码助手提供 OpenAI 兼容的推理后端
- NVMe 空间充足时以 SSD 卸载方式跑超大规模模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L1: chonk.cpp: sparse MoE inference on one NVIDIA GPU
> L76: OpenAI-compatible API at `http://127.0.0.1:8080/v1`
> L87: Apply patches/chonk-v2.4.patch to `llama.cpp` base `5090ef2882aa8c665218b633b840ef48afd186c0` for engine `2e9fb79bf

## 星数曲线

```mermaid
xychart-beta
    title "V3sr/chonk.cpp 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 363 --> 394
    line [365, 375, 382, 387, 392]
```

2026-12-26 365 → 2026-12-31 392（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `8b2b2a4d621f` · [字段定义](../../DATASET.md)*
