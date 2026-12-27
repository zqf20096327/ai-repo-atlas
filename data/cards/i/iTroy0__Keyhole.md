# iTroy0/Keyhole

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**让本地 MoE 大模型突破显存限制的推理引擎**

用 Rust 从零编写的 MoE 模型推理引擎，将专家权重分层放置于 VRAM、锁定 RAM 与 NVMe SSD，使超出显卡容量的模型可在单机运行。GPU 经 Vulkan 计算显存中的专家，CPU 用 AVX-512/AVX2 并行计算 RAM 中的专家，结合投机草稿与长提示批量计算。自带桌面应用负责模型下载（SHA-256 校验）、引擎启动与文件夹内操作；亦可经 OpenAI/Anthropic 兼容 API 或 Claude Code 调用。单请求串行，Linux 为预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家跨 VRAM/RAM/SSD 分层放置，按使用频率动态换位
- GPU+CPU 并行计算路径，支持 AVX-512/AVX2 CPU 内核
- 门控与 32 位参考对齐（KL 约 1e-9）的精确输出模式
- 提供桌面应用与 keyhole-cli，可同时服务 OpenAI 和 Anthropic API

## 适用场景

- 在显存装不下 MoE 模型的单机上做本地推理
- 把本地模型接入 Claude Code 或 OpenAI/Anthropic 客户端使用
- 让模型在指定文件夹内读文件、写文件并执行操作

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: Keyhole is an inference engine, written from scratch in Rust, for mixture-of-experts models bigger than the GPU. On
> L125: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 14 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 45
    line [5, 6, 8, 10, 19, 20, 21, 22, 26, 30, 33, 35, 37, 42]
```

2026-12-10 5 → 2026-12-27 42（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8fff1f6e85a3` · [字段定义](../../DATASET.md)*
