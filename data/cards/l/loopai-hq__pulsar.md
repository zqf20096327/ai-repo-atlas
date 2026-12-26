# loopai-hq/pulsar

⭐ 22 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/loopai-hq/pulsar) · 组织维护

**Apple Silicon 本地运行 Qwen/Muse Glimmer 的推理引擎**

面向 Apple Silicon Mac 的本地 LLM 推理引擎，支持启动 Qwen4-35B-A3B、Muse Glimmer 1.5、Qwen3.8-27B、Qwen3.6-35B-A3B 与 Inkling 2 Mini 等模型并提供 Web 聊天界面。机制上采用小模型猜测、大模型一步验证的推测解码，GPU 代码针对 Apple 芯片编写。同时暴露 OpenAI 与 Anthropic 格式的本地 API 端点，可接入 OpenCode、Claude Code、Codex 等编码代理。要求 M3 或更新芯片、macOS 26.4+、Python 3.12–3.14，按模型需 16–36 GB 以上内存。以 Releases 的 macOS arm64 压缩包分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理服务：启动后经 http://127.0.0.1:8000 提供聊天
- 推测解码机制：小模型猜测、大模型单步验证
- 暴露 OpenAI (/v1) 与 Anthropic 两种 API 端点供外部应用接入
- README 附多并发请求下的吞吐基准表

## 适用场景

- 在 MacBook 本地跑编码代理可用的开源模型
- 为已装的 OpenCode/Claude Code/Codex 提供本地模型后端
- 无网络环境下本地聊天与代码编辑

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Run Qwen and Muse Glimmer on your Mac, fast.
> L43: Any other app: use `http://127.0.0.1:8000/v1` (OpenAI) or `http://127.0.0.1:8000` (Anthropic).
> L76: A small model guesses the next few words. The big model checks the guesses in one step and keeps only the ones it a
> L81: - A Mac with an M3 chip or newer, on macOS 26.4 or later

## 星数曲线

```mermaid
xychart-beta
    title "loopai-hq/pulsar 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-26"]
    y-axis "stars" 13 --> 23
    line [14, 15, 16, 21, 22, 22]
```

2026-11-27 14 → 2026-12-26 22（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `aea5aa0f0dff` · [字段定义](../../DATASET.md)*
