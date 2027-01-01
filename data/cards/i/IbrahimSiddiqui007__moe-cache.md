# IbrahimSiddiqui007/moe-cache

⭐ 30 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/IbrahimSiddiqui007/moe-cache) · 个人维护

**在普通 PC 的 RAM+SSD 上运行超出内存的 MoE 大模型**

llama.cpp llama-server 的插件与启动器：将 MoE 模型实际用到的专家常驻 RAM，其余权重从 SSD 流式读取，从而在 32 GB RAM 的机器上运行 60-120 GB 的模型文件。启动时测量 RAM/GPU/磁盘并规划放置、上下文与 batch；提供聊天页面与 OpenAI 兼容 API，可接入多种 coding agent。无补丁开关时输出与官方 llama.cpp 构建一致，Mac 不支持。MIT 许可。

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

- 热专家缓存于 RAM、其余从 SSD 读取的 expert-offloading 机制
- 启动器测量本机 RAM/GPU/磁盘自动规划放置与上下文
- 带 SHA256 与构建证明校验的安装器（依赖 gh CLI）
- OpenAI 兼容 API 与聊天页面，支持 Hermes/OpenCode/Claude Code/Codex CLI/Aider 等代理

## 适用场景

- 在 32 GB 内存的 PC 上运行 60-120 GB 的 MoE 模型文件
- 为本地 coding agent 提供长上下文模型服务
- AMD/NVIDIA/Intel 显卡可选的本地推理部署

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  Run Mixture-of-Experts models bigger than your RAM with llama.cpp: the experts you use stay in RAM, the rest is rea
> L43: - **A plugin for llama.cpp's `llama-server`.** MoE models use only a few experts per token. When the file is bigger
> L49: - **Chat page, OpenAI-compatible API, coding agents.** Windows 11 and Linux. Free (MIT), no account, no telemetry (

## 星数曲线

```mermaid
xychart-beta
    title "IbrahimSiddiqui007/moe-cache 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01"]
    y-axis "stars" 21 --> 31
    line [23, 22, 23, 24, 25, 29, 30, 30]
```

2026-12-02 23 → 2027-01-01 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a60375d1190f` · [字段定义](../../DATASET.md)*
