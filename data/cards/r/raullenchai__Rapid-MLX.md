# raullenchai/Rapid-MLX

⭐ 4,255 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/raullenchai/Rapid-MLX) · [官网](https://rapidmlx.com) · 个人维护

**Apple Silicon 上的本地 LLM 推理服务器，专为编程 Agent 提供工具调用**

基于 MLX 的开源（Apache-2.0）推理服务器，提供 OpenAI 与 Anthropic 兼容的本地 API（含 /v1/messages 路由），聚焦编程 Agent 所需的可靠工具调用，内置 27 个工具调用解析模块与连续批处理、radix 前缀缓存。通过一条 `rapid-mlx launch <agent>` 命令为 Codex、Claude Code、OpenCode 等创建私有配置并启动服务；另提供桌面应用用于本地聊天与模型管理。仅支持 Apple Silicon（M 系列 Mac），无 Windows/Linux 桌面版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容的本地 API（/v1/chat/completions、/v1/responses、/v1/messages）
- 27 个工具调用解析模块，含自动检测回退
- 一条命令为多个编程 Agent 创建私有配置并启动服务
- 连续批处理与 radix 前缀缓存，支持 KV 缓存量化

## 适用场景

- 在 Mac 上用本地模型运行 Codex、Claude Code 等编程 Agent
- 为接受 OpenAI/Anthropic 兼容端点的应用提供本地后端
- 本地聊天、管理模型并使用视觉、语音与图像生成（桌面版）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L40:  Rapid-MLX is an open-source (Apache 2.0) OpenAI- and Anthropic-compatible LLM inference server for Apple Silicon, 
> L137: Use Rapid-MLX as a local backend for agents, apps, or your own code. If a

## 星数曲线

```mermaid
xychart-beta
    title "raullenchai/Rapid-MLX 星数(近 24 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 4130 --> 4266
    line [4141, 4145, 4152, 4157, 4158, 4164, 4163, 4168, 4169, 4174, 4179, 4188, 4190, 4192, 4191, 4199, 4208, 4218, 4226, 4231, 4236, 4241, 4245, 4255]
```

2026-11-13 4,141 → 2026-12-12 4,255（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `67b400c14f6f` · [字段定义](../../DATASET.md)*
