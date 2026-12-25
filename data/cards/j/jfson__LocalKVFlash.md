# jfson/LocalKVFlash

⭐ 11 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/jfson/LocalKVFlash) · [官网](https://jfson.github.io/LocalKVFlash/) · 个人维护 · 中文 README

**让 16-48GB 笔记本用 SSD 扩展统一内存跑本地 LLM 的 SDK/CLI/桌面应用**

本地 LLM 的统一内存扩展引擎：借用空闲 NVMe SSD 空间存放 KV-Cache 与冷表数据，使低内存电脑运行更大的开源模型，退出时释放全部占用（README 声明 0 B 残留）。通过 OpenAI 兼容与 Ollama 代理端口提供服务，内置 6 层加速器（DFlash、MTP、EAGLE-3 等）自动按模型探测。不捆绑模型权重，需经 LM Studio 或 Hugging Face 自行下载；Python/TypeScript SDK 与 macOS/Windows/Linux 桌面应用一并提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 4KiB NVMe 直接 Slab + Radix Tree 的 KV-Cache 卸载与跨会话恢复
- 6 层无损加速器（DFlash、EAGLE-3、MTP 等）按模型自动探测
- 提供 Python SDK、TypeScript SDK、npm CLI 与 macOS/Windows/Linux 桌面应用
- OpenAI 兼容与 Ollama 代理端口（:8100/v1、:8100）

## 适用场景

- 在 16GB/24GB 内存笔记本上运行 30B+ 本地模型
- 为本地 Agent 提供多会话 KV 恢复与共享的推理服务端口
- 在 Windows/Linux 上通过 GGUF 运行本地开源模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Run local LLMs on your Mac/PC at up to `120 tok/s` (rivaling commercial APIs) — expanding unified memory far beyon
> L63: > **Important:** LocalKVFlash is an acceleration & unified-memory engine — it does **not** bundle multi-GB model we
> L100: Desktop App / CLI / Agent ─▶ OpenAI (:8100/v1) & Ollama (:8100) ─▶ 6-Tier Lossless Accelerators

## 星数曲线

```mermaid
xychart-beta
    title "jfson/LocalKVFlash 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 12
    line [3, 9, 10, 11, 11]
```

2026-12-14 3 → 2026-12-25 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `b73ca59c5067` · [字段定义](../../DATASET.md)*
