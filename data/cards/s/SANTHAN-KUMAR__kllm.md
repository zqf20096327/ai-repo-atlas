# SANTHAN-KUMAR/kllm

⭐ 60 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/SANTHAN-KUMAR/kllm) · [官网](https://santhan-kumar.github.io/kllm/) · 个人维护

**在 Kaggle 免费 T4 上为编码 agent 提供本地 OpenAI/Anthropic API 网关**

kllm 通过 llama.cpp 在 Kaggle 免费 Tesla T4 上运行 Qwen 等任意 GGUF 模型，并在本机 127.0.0.1 暴露 OpenAI 与 Anthropic 兼容端点。本机 relay 自动启动、续接（应对 Kaggle 12 小时上限）与停止 notebook，保持 prompt cache；支持 256K 上下文、多 agent 并行工作区（git worktree、检查点、审批与守卫）。需已验证手机号的 Kaggle 账号，每周约 30 GPU 小时配额，无需本地 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机 relay 自动启动/续接/停止 Kaggle notebook，跨 12 小时上限迁移会话
- 127.0.0.1:8080 同时提供 OpenAI 与 Anthropic 兼容 API，模型为任意 GGUF（面板含 46 个模型）
- Agents 工作区：git worktree 隔离、检查点、权限审批、危险命令守卫与 cron 调度
- 提供 claude-kllm 一键配置及 opencode/Cursor 等工具的连接页

## 适用场景

- 为多工具（Claude Code、opencode、Cursor）提供统一本地模型端点

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L34: **kllm runs open-weight LLMs on Kaggle's free GPUs and gives your coding tools a local API for them.**
> L35: It serves Qwen and other GGUF models (including abliterated ones) through llama.cpp on two free Tesla T4s,
> L144: The relay speaks both the OpenAI and the Anthropic API at `http://127.0.0.1:8080`. Requests from your own

## 星数曲线

```mermaid
xychart-beta
    title "SANTHAN-KUMAR/kllm 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 0 --> 65
    line [3, 4, 5, 26, 27, 29, 30, 31, 32, 53, 54, 57, 58, 59, 60, 60]
```

2026-11-19 3 → 2026-12-18 60（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4377b8bb0708` · [字段定义](../../DATASET.md)*
