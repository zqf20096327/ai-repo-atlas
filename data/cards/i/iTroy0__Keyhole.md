# iTroy0/Keyhole

⭐ 90 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**Rust 编写的 MoE 本地推理引擎：AMD 显卡跑超显存大模型**

用 Rust 从零编写的 mixture-of-experts 模型推理引擎，附带桌面应用：应用负责下载模型（SHA-256 校验）、启动引擎并让模型在工作文件夹中操作，每步展示、命令先询问。核心机制是按使用频率把专家分配到 VRAM/锁定内存，大模型再加 NVMe 第三层；CPU 用 AVX-512/AVX2 与 GPU 并行计算，配合起草头推测解码。限制包括一次只处理一个请求、长上下文降速。Windows 提供免安装 zip，Linux 提供 tar 包与 CLI。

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

- 专家分层放置：VRAM 存高频专家、锁定内存存其余，超大模型再加 NVMe 层
- Rust 主机 + 手写 Vulkan GPU 内核，CPU 侧 AVX-512/AVX2 内核并行计算
- 起草头推测解码，每次前向保留多个 token
- serve 模式同时提供 OpenAI 与 Anthropic 兼容 API，含流式、工具调用与图片

## 适用场景

- 在 16 GB AMD 显卡 + 32 GB 内存的 PC 上本地跑 30B 以上 MoE 模型
- 把本地模型作为 Claude Code 或 OpenCode 的后端写代码
- 终端里用 keyhole-cli 无窗口运行并对外开放 API

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **Keyhole runs AI models bigger than your graphics card, fast and exact.** It is an engine for mixture-of-experts m
> L132: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 93
    line [5, 6, 8, 10, 19, 20, 21, 22, 26, 30, 33, 35, 37, 42, 50, 67, 75, 85, 85]
```

2026-12-10 5 → 2027-01-02 85（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d05e54e04814` · [字段定义](../../DATASET.md)*
