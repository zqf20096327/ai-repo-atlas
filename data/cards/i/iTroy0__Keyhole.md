# iTroy0/Keyhole

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**在显存不够的 GPU 上高速运行超大 MoE 模型的本地推理引擎**

用 Rust 与 Vulkan 从零编写的 MoE 推理引擎，将 GGUF 模型的专家分层放置于 VRAM、锁定内存与 NVMe SSD，配合 CPU（AVX-512/AVX2）与 GPU 并行计算、草稿头投机解码与 Vulkan 手写内核。自带桌面应用：下载模型（SHA-256 校验）、启动引擎、在用户文件夹内读写与执行命令；也可通过 keyhole-cli 以 OpenAI 与 Anthropic 兼容 API 对外服务，供 Claude Code、OpenCode 等客户端接入。Windows 提供约 50 MB 免安装 zip，Linux 为预览版；单请求串行，长上下文降速。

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

- 专家分层放置：VRAM 常用专家、RAM 其余、NVMe 兜底（Flash-Next 102 GB 文件可运行）
- 宣称门控层与 32-bit 参考输出 KL 约 1e-9 的 exact 模式
- 自带应用下载模型并在文件夹内执行读写/命令，逐步展示、命令先询问
- OpenAI 与 Anthropic 兼容 API（流式、工具调用、图片），--lan 可开放局域网

## 适用场景

- 在 16 GB 显卡 + 32 GB 内存 PC 上本地运行 35B 级 MoE 模型
- 作为本地 API 服务接入 Claude Code 或 OpenAI/Anthropic 客户端写代码
- 让模型在指定文件夹内读取、生成文件并执行命令

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: Keyhole is an inference engine, written from scratch in Rust, for mixture-of-experts models bigger than the GPU. On
> L125: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3 --> 35
    line [5, 6, 8, 10, 19, 20, 21, 22, 26, 30, 33]
```

2026-12-10 5 → 2026-12-24 33（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f5f7a4595579` · [字段定义](../../DATASET.md)*
