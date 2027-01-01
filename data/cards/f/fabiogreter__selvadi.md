# fabiogreter/selvadi

⭐ 12 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/fabiogreter/selvadi) · 个人维护

**为 Apple Silicon 提供 Qwen 模型本地 Metal 推理服务**

Rust 编写的 Metal 推理服务器，将 Perplexity 的 lily 引擎移植到 Qwen3.8-Flash-Next，同时运行 Qwen4-35B-A3B，通过 OpenAI 兼容 API（/v1/chat/completions 等）对外提供服务。针对该模型手写 Metal 内核、流水化解码、使用模型自带 draft head 做投机解码，会话状态分 GPU/磁盘/持久前缀三级缓存。提供 q4-xl 与 q4 两种 4-bit 检查点；低内存机器启用 expert cache 从磁盘流式加载专家权重。硬件要求 M5 或更新、macOS 26、64/128 GB 统一内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API（含 tools 与 reasoning_content），并针对 opencode 开发调试
- 使用模型自带 draft head 的投机解码，每响应携带 timings（prefill/decode 速率、draft 接受率）
- 三级会话缓存：常驻 GPU 会话、磁盘迁移、持久前缀共享
- expert cache 使 64 GB 机器可运行完整检查点

## 适用场景

- 在自己的 Apple Silicon 机器上本地运行 Qwen3.8-Flash-Next 推理服务
- 为 opencode 等 agent 工具提供本地 OpenAI 兼容推理后端
- 64 GB 内存设备上通过 expert cache 运行大模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: selvadi is a Metal inference server for Apple Silicon that serves
> L4: Qwen3.8-Flash-Next and Qwen4-35B-A3B over an OpenAI-compatible API. Its
> L55: The API is OpenAI-compatible (`/v1/chat/completions`, `/v1/completions`,

## 星数曲线

```mermaid
xychart-beta
    title "fabiogreter/selvadi 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-30 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `62f6dc1a290a` · [字段定义](../../DATASET.md)*
