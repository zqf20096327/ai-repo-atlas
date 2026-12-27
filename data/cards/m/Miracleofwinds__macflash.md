# Miracleofwinds/macflash

⭐ 22 · Objective-C++ · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Miracleofwinds/macflash) · [官网](https://miracleofwinds.github.io/macflash/) · 个人维护 · 中文 README

**在 16–128 GB Mac 上本地运行 Qwen4-35B-A3B 的推理引擎**

基于 llama.cpp 打补丁构建的 Apple Silicon 本地推理引擎，专注 Qwen4-35B-A3B 单一模型：高频 MoE 专家常驻 Metal 显存，冷门专家经 F_NOCACHE 从 SSD 按需读取，配两级 SSD 前缀缓存与运行时不重启的热缩/扩容内存守护。启动器仅依赖 Python 3.9+ 标准库，提供 OpenAI 兼容接口、Anthropic /v1/messages 端点与浏览器聊天界面，按统一内存自动规划量化、上下文与专家分配。仅官方支持该单一模型，其他 GGUF 为实验性。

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

- 基于 llama.cpp 的补丁引擎：MoE 专家 Metal 常驻 + SSD 按需流式读取
- 256K 上下文窗口与两级 SSD 前缀缓存
- 运行中 98.77 ms 内热缩 3.93 GiB 内存、无重启弹性扩容（Patch 14–15）
- 同时暴露 OpenAI 兼容 /v1/chat/completions 与 Anthropic /v1/messages API

## 适用场景

- 在 24 GB 内存的 Mac 上本地运行 32 GB 级大模型
- 给 Claude Code 等客户端提供本地 OpenAI/Anthropic 兼容 API
- 长上下文（256K）代码与文档处理任务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: MacFlash 当前专注于把 **Qwen4-35B-A3B** 在 Apple Silicon（16 GB – 128 GB）上的显存占用与生成速度做到极致。启动器仅依赖 Python 3.9+ 标准库，直接暴露 OpenAI
> L61: `./macflash serve` 直接启动经过 Patch 1–15 优化的 `llama-server`，并在后台挂载轻量级 Patch 14–15 弹性内存守护线程（可用 `--no-elastic` 关闭），零跳转发、低

## 星数曲线

```mermaid
xychart-beta
    title "Miracleofwinds/macflash 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 23
    line [15, 17, 19, 22, 21, 22, 22]
```

2026-12-18 15 → 2026-12-27 22（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `284006caad4d` · [字段定义](../../DATASET.md)*
