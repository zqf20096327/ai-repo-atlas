# iTroy0/Keyhole

⭐ 30 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**本地 MoE 大模型推理引擎：专家分布 VRAM/RAM/SSD**

用 Rust 从零实现的推理引擎，面向超过显存容量的 mixture-of-experts 模型：VRAM 存高频专家、锁定 RAM 存其余、NVMe 作为第三层（Flash-Next），CPU 与 GPU 并行计算且专家不跨 PCIe。带桌面应用：下载模型（SHA-256 校验）、启动引擎、在工作文件夹中读写执行。另可通过 keyhole-cli 同时提供 OpenAI 与 Anthropic 兼容 API，供 Claude Code、OpenCode 等客户端调用。目前一次仅处理一个请求，Linux 为预览版。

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

- 专家分层放置：VRAM/锁定 RAM/NVMe，CPU+GPU 并行、无 PCIe 传输
- 预测头与批量长读取，自报在参考 PC 上写速 5.0–9.7 倍于 llama.cpp
- 自研 Vulkan 内核与 AVX-512/AVX2 CPU 内核
- OpenAI 与 Anthropic 兼容 API，支持流式、工具调用与图片

## 适用场景

- 在 16 GB 显卡上运行超过显存容量的 MoE 模型
- 让模型直接读写本地文件夹中的代码与文件
- 通过本地 API 端点接入 Claude Code 或 OpenAI/Anthropic 客户端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: Keyhole is an inference engine, written from scratch in Rust, for mixture-of-experts models bigger than the GPU. On
> L126: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 10 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 32
    line [5, 6, 8, 10, 19, 20, 21, 22, 26, 30]
```

2026-12-10 5 → 2026-12-23 30（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5a247a6d5b42` · [字段定义](../../DATASET.md)*
