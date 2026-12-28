# iTroy0/Keyhole

⭐ 50 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**在显卡显存放不下的本地 MoE 模型上做快速推理的引擎与应用**

用 Rust 从零编写的 mixture-of-experts 推理引擎，附带桌面应用：应用负责下载模型（SHA-256 校验、断点续传）、启动引擎并在用户文件夹中工作。机制：常用专家驻留 VRAM、其余驻留锁定 RAM，超大规模模型再下沉 NVMe；CPU（AVX-512/AVX2）与 GPU 并行计算，配合草稿头推测解码与 Vulkan 手写内核。提供 OpenAI/Anthropic 兼容的本地 API 服务、Claude Code 接入和 keyhole-cli。限制：一次处理一个请求；长上下文降低速度。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家分层驻留：VRAM 存高频专家，RAM/NVMe 存其余，避免磁盘等待
- CPU（AVX-512/AVX2）与 GPU 并行计算同层专家
- 草稿头推测解码，一次 pass 保留 4.2 个 token（基准示例）
- keyhole-cli serve 同时提供 OpenAI 与 Anthropic 兼容 API（127.0.0.1:8080/v1）

## 适用场景

- 在 16 GB 显卡上运行超过显存容量的 MoE 大模型
- 为 Claude Code 或 OpenAI/Anthropic 客户端提供本地模型后端
- 让模型在指定文件夹中读写文件、执行操作（每步可见、命令先询问）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **Keyhole runs AI models bigger than your graphics card, fast and exact.** It is an engine for mixture-of-experts m
> L123: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080
> L99: Qwen4-35B-A3B uses 8 of 256 in each of its 40 layers. Keyhole keeps the ones used most closest at hand.

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1 --> 54
    line [5, 6, 8, 10, 19, 20, 21, 22, 26, 30, 33, 35, 37, 42, 50]
```

2026-12-10 5 → 2026-12-28 50（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `faf8fc9ca869` · [字段定义](../../DATASET.md)*
