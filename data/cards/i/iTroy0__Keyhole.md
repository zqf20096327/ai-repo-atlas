# iTroy0/Keyhole

⭐ 35 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**本地 MoE 推理引擎：专家分层放 VRAM/RAM/SSD 超显存运行**

用 Rust 与 Vulkan 从零编写的 MoE 模型推理引擎，面向超出 GPU 显存的模型：将专家按使用频率分层放置于 VRAM、锁定内存与 NVMe，CPU 与 GPU 并行计算各层专家，配合起草头投机解码与批量长读。自带桌面应用（含聊天、模型下载与 SHA-256 校验、实时预览），并经 OpenAI/Anthropic 兼容 API 或 Claude Code/OpenCode 接入。Windows 提供免安装 zip，Linux 为预览版；限制包括一次一个请求、长上下文降速。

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

- 专家分层放置于 VRAM、锁定 RAM 与 NVMe，GPU 与 CPU 同时计算
- 草稿头投机解码，一次前向保留约 4.2 token
- 自带桌面应用：模型下载、SHA-256 校验、聊天与实时页面预览
- 提供 OpenAI 与 Anthropic 兼容 API（含流式、工具调用、图片）

## 适用场景

- 在 16 GB 显卡上运行参数量超出显存的 MoE 模型
- 把本地模型接入 Claude Code 或 OpenCode 处理文件夹内的任务
- 通过本地 API 端点给现有 OpenAI/Anthropic 客户端供模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: Keyhole is an inference engine, written from scratch in Rust, for mixture-of-experts models bigger than the GPU. On
> L103: One layer, two compute paths: the Rust host loads the GGUF files and schedules the work; the GPU computes the expe
> L125: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "iTroy0/Keyhole 星数(近 12 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 38
    line [5, 6, 8, 10, 19, 20, 21, 22, 26, 30, 33, 35]
```

2026-12-10 5 → 2026-12-25 35（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `30008fce8a21` · [字段定义](../../DATASET.md)*
