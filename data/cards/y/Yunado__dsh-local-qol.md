# Yunado/dsh-local-qol

⭐ 31 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Yunado/dsh-local-qol) · 个人维护

**为 DeepSeek Harness 提供本地 Qwen3.8 运行增强的插件**

一个面向 DeepSeek Harness（DSH）的 quality-of-life 插件，用于通过 OpenAI 兼容服务器运行本地或远程 LLM（Qwen3.8/MiniMax/DeepSeek/GLM 等），不修改核心。提供四种 wire dialect（llama.cpp/NInfer/TabbyAPI/oMLX）、off/low/medium/high/max 五档 effort 阶梯与逐档 thinking 预算（默认 2048–16384）、按绝对 token 触发的压缩后端、设置 tab 中的命名 profile 编辑器，以及流完整性检查与工具变更系统提示。要求 DSH 主程序 0.3.0-alpha.1 以上及指定 Node 版本，通过 dsh plugin 命令安装，含 v0.3.x→v0.4.x 迁移脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 OpenAI 兼容适配器覆盖四种 wire dialect（llama.cpp/NInfer/TabbyAPI/oMLX）
- 五档 effort 阶梯（off–max）与逐档 thinking 预算，默认 2048/4096/8192/16384
- 绝对 token 触发的自动压缩，摘要调用强制关闭 thinking
- 流完整性检查：无 finish_reason 即报 PROVIDER_PROTOCOL_ERROR

## 适用场景

- 在本地 llama-server 上通过 DSH 使用 Qwen3.8 并控制 thinking 预算
- 为不同本地模型 family 配置 effort 映射与输出帽
- 升级 DSH profile 时迁移旧 preset id 与会话日志

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: A quality-of-life plugin for DeepSeek Harness (DSH) for running **local or remote OpenAI-compatible LLM servers** (Q
> L12: - **Serving engines**: any OpenAI-compatible `/v1` server, with dedicated wire dialects for llama.cpp `llama-server
> L90: - **One OpenAI-compatible adapter with four wire dialects.** `llamacpp` covers standard llama-server-compatible sta

## 星数曲线

```mermaid
xychart-beta
    title "Yunado/dsh-local-qol 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 33
    line [32, 31, 31]
```

2026-12-17 32 → 2026-12-19 31（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8447971c9615` · [字段定义](../../DATASET.md)*
