# IbrahimSiddiqui007/moe-cache

⭐ 30 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/IbrahimSiddiqui007/moe-cache) · 个人维护

**让内存装不下的 MoE 大模型在本地 llama.cpp 上运行**

njae（v0.4.0 前名 moe-cache）是 llama.cpp llama-server 的插件加启动器，不改 fork：把常用专家常驻 RAM、罕用专家按需从 SSD 读取，从而运行超过内存容量的 MoE 模型（如 76 GB 文件配 32 GB RAM）。启动器开机检测 RAM/GPU/磁盘并规划放置，提供聊天页面、OpenAI 兼容 API 与编码 agent 接入。支持 Windows 11（Vulkan/CUDA）与 Linux，不支持 Mac；MTP drafting 默认关闭，含 SHA256/构建证明校验的安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专家卸载机制：热专家驻 RAM、冷专家按需读 SSD，运行超内存的 MoE 模型
- llama-server 插件形式，捆绑官方 llama.cpp b13565 加小补丁集
- 启动器检测本机 RAM/GPU/磁盘后规划放置，--dry-run 可打印决策
- 提供聊天页面、OpenAI 兼容 API 与 coding agent 连接（njae connect opencode）

## 适用场景

- 本地运行超出 RAM 容量的 Qwen3/gpt-oss/GLM/DeepSeek 等 MoE 模型
- 用本地大模型驱动编码 agent（njae launch --agent）
- 显存不足时把模型权重分层放到 GPU/RAM/SSD 上运行
- 在低配笔记本上跑量化长上下文对话

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Run Mixture-of-Experts models bigger than your RAM with llama.cpp. The experts you use stay in RAM; the rest is rea
> L59: - 🧠 **A plugin for llama.cpp's `llama-server`**, no fork: the kits bundle the official llama.cpp b13565 plus a smal
> L62: - 💬 **Chat page, OpenAI-compatible API, coding agents** on Windows 11 and Linux. MIT, no account, no telemetry (pri

## 星数曲线

```mermaid
xychart-beta
    title "IbrahimSiddiqui007/moe-cache 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 21 --> 31
    line [23, 22, 23, 24, 25, 29, 30, 30]
```

2026-12-03 23 → 2027-01-02 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `cccfe75d28d6` · [字段定义](../../DATASET.md)*
