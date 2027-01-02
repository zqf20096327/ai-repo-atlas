# simplexai-labs/PolyStrata

⭐ 3,396 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/simplexai-labs/PolyStrata) · [官网](https://heylinger.com/docs/models/polystrata) · 组织维护

**在个人 PC 本地运行大型 MoE 模型的推理引擎，提供本地 API**

从零实现的 C++/CUDA/HIP/Metal 推理引擎（自称非 llama.cpp 封装），面向大型 MoE 模型及 /v1/realtime 语音+视觉场景，运行于普通 PC 与 Apple Silicon Mac，内置 CUDA 而无需外部安装，MIT 许可。安装后通过 polystrata setup 下载并后台启动模型，在 127.0.0.1:8080 暴露 OpenAI/Anthropic 兼容 API，支持连接 Claude Code、Codex CLI、OpenCode 等编码代理，并提供 benchmark、doctor、status/stop 等子命令；附 18 个模型的兼容性与显存/内存需求表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 C++/CUDA/HIP/Metal 推理引擎，支持 MoE 模型与 /v1/realtime 语音+视觉
- 本地提供 OpenAI/Anthropic 兼容 API（/v1/messages、/v1/realtime）
- 一键连接 Claude Code / Codex CLI / OpenCode 并自动启动模型
- Windows/Linux/macOS 安装脚本，附 polystrata benchmark 与 doctor 诊断

## 适用场景

- 在自己的 Windows/Linux/Mac PC 上离线运行大模型
- 让 Claude Code 等编码代理调用本地模型
- 在 8GB 显存笔记本上跑 35B 级 MoE 模型
- 本地部署全双工语音+视觉实时服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  A standalone C++/CUDA/HIP/Metal inference engine built from first principles (not a <code>llama.cpp</code> wrapper)
> L44: Check or stop anytime with `polystrata status` and `polystrata stop`. API listens on `http://127.0.0.1:8080/v1` (lo
> L54: Because `-d` keeps the server running in the background, you stay in the same terminal. If a model is installed but

## 星数曲线

```mermaid
xychart-beta
    title "simplexai-labs/PolyStrata 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1747 --> 3519
    line [1894, 1977, 2065, 2134, 2262, 2405, 2455, 2520, 2583, 2635, 2706, 2743, 2808, 2874, 2924, 2977, 3024, 3060, 3088, 3129, 3159, 3202, 3237, 3306, 3341, 3372, 3372]
```

2026-12-04 1,894 → 2027-01-02 3,372（+1,478）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `37c2fcea46c5` · [字段定义](../../DATASET.md)*
