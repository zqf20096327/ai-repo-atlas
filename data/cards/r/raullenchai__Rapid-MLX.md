# raullenchai/Rapid-MLX

⭐ 4,241 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/raullenchai/Rapid-MLX) · [官网](https://rapidmlx.com) · 个人维护

**面向 Apple Silicon 开发者的本地 LLM 推理服务器，主打编码 agent 场景**

基于 MLX 的本地推理服务器，提供 OpenAI（/v1/chat/completions、/v1/responses）与 Anthropic Messages（/v1/messages）两种兼容 API，内置连续批处理、radix 前缀缓存与 27 个工具调用解析模块，定位为编码 agent 的本地后端。通过 `rapid-mlx launch` 一条命令为 Claude Code、Codex、OpenCode 等 agent 建立私有配置并启动服务；另提供 macOS Desktop 应用（聊天/模型管理/语音/图像生成）与社区基准测试发布。仅支持 Apple Silicon Mac，Windows/Linux 桌面版尚不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic Messages 双兼容本地 API
- 27 个工具调用解析模块与自动检测回退
- `rapid-mlx launch <agent>` 一条命令接入多种编码 agent
- 连续批处理 + radix 前缀缓存 + 量化 KV cache

## 适用场景

- 在 Mac 上用本地模型运行 Claude Code / Codex 等编码 agent
- 为接受 OpenAI 或 Anthropic 兼容端点的应用提供本地后端
- 本地聊天、模型管理与基准测试对比

## 场景标签

`推理引擎` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L30:  Rapid-MLX is an open-source (Apache 2.0) OpenAI- and Anthropic-compatible LLM inference server for Apple Silicon, 
> L127: Use Rapid-MLX as a local backend for agents, apps, or your own code. If a
> L110: |**Local API**|OpenAI (`/v1/chat/completions`, `/v1/responses`) and Anthropic Messages (`/v1/messages`)|OpenAI and

## 星数曲线

```mermaid
xychart-beta
    title "raullenchai/Rapid-MLX 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4101 --> 4248
    line [4113, 4126, 4132, 4134, 4141, 4145, 4152, 4157, 4158, 4164, 4163, 4168, 4169, 4174, 4179, 4188, 4190, 4192, 4191, 4199, 4208, 4218, 4226, 4231, 4236, 4236]
```

2026-11-08 4,113 → 2026-12-08 4,236（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3f3504a1deb3` · [字段定义](../../DATASET.md)*
