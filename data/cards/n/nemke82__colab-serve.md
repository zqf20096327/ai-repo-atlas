# nemke82/colab-serve

⭐ 4 · Shell · MIT · 推送 2026-12-05 · [GitHub](https://github.com/nemke82/colab-serve) · [官网](https://nemke82.github.io/colab-serve/) · 个人维护

**一条命令租用 Colab GPU 并在本地提供 OpenAI/Anthropic 兼容 LLM 端点**

通过 Google Colab CLI 分配一台 GPU 虚拟机（T4/L4/A100/H100/G4），在 VM 上以 llama.cpp 或 Project Maya 启动推理服务，经 SSH 隧道映射到本机 127.0.0.1:18200，同时暴露 OpenAI 兼容与 Anthropic 兼容 API 和聊天 Web UI。内置 Qwen 3.5、GLM 4.x/5.3、Gemma 4 的 abliterated 模型 profile，其他 GGUF 模型可写六行 profile 接入。stop.sh 关停会话并核查计费归零，orphans.sh 清理泄漏的会话。需 Colab 付费档与已认证的 colab CLI。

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

- 本地暴露 OpenAI 与 Anthropic 双兼容 API 端点及 Web UI
- 预置按 GPU 显存匹配的 abliterated GGUF 模型 profile（T4 至 G4）
- stop.sh/orphans.sh 会话关停与计费核查、泄漏会话回收
- 自定义模型仅需六行 profile 环境变量文件

## 适用场景

- 在没有本地 GPU 的笔记本上运行开源大模型 API
- 让 Claude Code 等编程代理走自选开源模型
- 按小时计费临时使用 A100/H100 级别算力做推理

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: It starts an inference server and tunnels it to your laptop at `http://127.0.0.1:18200`. You get an
> L7: **OpenAI-compatible** API, an **Anthropic-compatible** API (so Claude Code works) and a chat web UI.
> L221: - **Engines:** `ENGINE=llama` (default) uses `remote/provision.sh`. `ENGINE=maya` uses `remote/provision-maya.sh` 

## 星数曲线

```mermaid
xychart-beta
    title "nemke82/colab-serve 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2026-12-18"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-18 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cef001ad2609` · [字段定义](../../DATASET.md)*
