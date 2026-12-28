# Nevern1y/Basalt-Ampere-Next

⭐ 26 · C++ · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Nevern1y/Basalt-Ampere-Next) · 个人维护

**在消费级 GPU 上本地运行大模型的 Basalt 独立分支**

Basalt 的独立分叉，面向 Windows/Linux x64 提供 ZIP 下载包，通过 python launch.py 启动模型库并在本地暴露 OpenAI 兼容 API。核心工作在推理引擎内部：10 个原生 CUDA 适配器、MoE 专家的 CPU/GPU 分层放置、统一显存预算与 WDDM/DXGI 感知的 RAM 预留、前缀与会话状态复用。权重超过 VRAM 时将低频专家移至系统内存。本地实测限于单卡 RTX 3080 10GB，多数适配器仅通过编译与单元检查，尚待全权重端到端验证，并公开征集社区测试报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个原生 CUDA 适配器，另有 GGUF/Safetensors 经共享启动器运行
- MoE 专家 CPU/GPU 分层放置与统一显存/RAM 预算管理
- 会话前缀与模型状态复用，长上下文 4K→256K 已验证
- OpenAI 兼容 API（127.0.0.1:19940/v1）

## 适用场景

- 在 10GB 级消费显卡上运行超过显存容量的 MoE 模型
- 为本地聊天与 coding agent 提供本地推理后端
- 在 Windows 上进行长上下文推理并控制内存占用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L26: Basalt Ampere Next is an independent fork of Basalt. We work inside the inference engine, from the CUDA kernels tha
> L108: Point your OpenAI-compatible client at `http://127.0.0.1:19940/v1` and select `local`. The first request loads the

## 星数曲线

```mermaid
xychart-beta
    title "Nevern1y/Basalt-Ampere-Next 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 7 --> 27
    line [8, 15, 20, 22, 26]
```

2026-12-24 8 → 2026-12-28 26（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c1f0e7f511f3` · [字段定义](../../DATASET.md)*
