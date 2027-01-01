# iTroy0/Keyhole

⭐ 85 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**面向 AMD Radeon 玩家 PC 的本地 MoE 大模型推理引擎与应用**

用 Rust 从零编写的 mixture-of-experts 模型推理引擎，附自带桌面应用：应用负责下载 GGUF 模型文件（SHA-256 校验）、启动引擎并让模型在用户文件夹内工作。机制上把常用 expert 常驻 VRAM、其余放锁定 RAM（大模型再加 NVMe 层），GPU 与 CPU（AVX-512/AVX2）并行计算，配合 drafting head 的推测解码。提供 Exact 与 Never waiting 两种模式。限制：一次只处理一个请求，长上下文降速。通过 zip 包分发，无需安装，自带 Node.js。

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

- MoE expert 分层放置：VRAM/锁定 RAM/NVMe 三级存储
- GPU 与 CPU 同时计算，hand-written Vulkan 内核
- 推测解码每次推理通过约 4.2 个 token
- 对外提供 OpenAI 与 Anthropic 兼容 API（127.0.0.1:8080/v1），支持流式、工具调用与图片

## 适用场景

- 在 16 GB 显存的 Radeon 显卡上运行超过 VRAM 容量的本地大模型
- 给 Claude Code 等编码工具接本地模型推理
- 在局域网内为多台设备提供模型 API 服务
- 本地读取/写入文件夹的代理式任务

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: **Keyhole runs AI models bigger than your graphics card, fast and exact.** It is an engine for mixture-of-experts m
> L101: One layer, two compute paths: the Rust host loads the GGUF files and schedules the work; the GPU computes the expe
> L123: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 18 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 0 --> 93
    line [5, 6, 8, 10, 19, 20, 21, 22, 26, 30, 33, 35, 37, 42, 50, 67, 75, 85]
```

2026-12-10 5 → 2027-01-01 85（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3ec9159f9bfb` · [字段定义](../../DATASET.md)*
