# iTroy0/Keyhole

⭐ 85 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/iTroy0/Keyhole) · 个人维护

**给游戏 PC 玩家：在显存放不下的 MoE 大模型上跑本地 LLM**

用 Rust 从零编写的 MoE 模型推理引擎，附带一个桌面应用：应用负责下载 GGUF 模型文件（SHA-256 校验）、启动引擎并在用户指定文件夹内工作。机制上按使用频率把专家分层放置于 VRAM、锁定内存与 NVMe，CPU/GPU 并行计算，配合起草头推测解码与批量长读取；支持 exact 与更快等模式，并提供 CLI 以 OpenAI/Anthropic 兼容 API 对外服务。声明限制包括一次只处理一个请求、长上下文降速。Apache 2.0 许可。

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

- Rust 从零编写、手写 Vulkan 内核的 MoE 推理引擎，带独立桌面应用与 CLI
- 专家分层放置：VRAM/锁定内存/NVMe 三级，CPU 用 AVX-512/AVX2 并行计算
- 起草头推测解码（最多提前 7 个 token）与批量长 prompt 读取
- 以 OpenAI 与 Anthropic 兼容 API 提供服务，支持流式、工具调用与图片

## 适用场景

- 在 16 GB AMD 显卡的游戏 PC 上本地运行超大 MoE 模型
- 把本地模型接入 Claude Code 或 OpenAI/Anthropic 客户端使用
- 用 CLI 在无窗口环境下以 API 方式服务本地模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L18: **Keyhole runs AI models bigger than your graphics card, fast and exact.** It is an engine for mixture-of-experts m
> L131: - **OpenAI and Anthropic clients**: `keyhole-cli serve qwen4-35b-iq4xs` serves both APIs at `http://127.0.0.1:8080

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `305fdf730b2e` · [字段定义](../../DATASET.md)*
