# raullenchai/Rapid-MLX

⭐ 4,300 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/raullenchai/Rapid-MLX) · [官网](https://rapidmlx.com) · 个人维护

**面向 Apple Silicon 编码 agent 的本地 LLM 推理服务器**

基于 MLX 的本地推理服务器，提供 OpenAI（/v1/chat/completions、/v1/responses）与 Anthropic Messages（/v1/messages）兼容端点，支持连续批处理、radix 前缀缓存与 27 个工具调用解析模块，定位为编码 agent 的本地后端。通过一条 launch 命令为 Claude Code、Codex、OpenCode 等 agent 建立私有配置并启动服务；另提供 macOS Desktop 应用用于聊天、模型管理与多模态。安装走 curl 引导脚本、Homebrew 或 pip，需 Python 3.12+ 与 M 系列 Mac。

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

- 同时提供 OpenAI 与 Anthropic Messages 兼容的本地 API 端点
- 27 个工具调用解析模块（含自动检测回退）
- 连续批处理与 radix 前缀缓存（磁盘保存/启动恢复）
- 一条命令为多个编码 agent 建立私有配置并启动

## 适用场景

- 在 Mac 上用本地模型运行 Claude Code/Codex 等编码 agent
- 为接受 OpenAI/Anthropic 端点的客户端提供本地后端
- 通过 SDK 示例接入自己的应用代码
- 在桌面应用中本地聊天并管理模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L40:  Rapid-MLX is an open-source (Apache 2.0) OpenAI- and Anthropic-compatible LLM inference server for Apple Silicon, 
> L116: ||Rapid-MLX|oMLX|Ollama|LM Studio|mlx-lm (`mlx_lm.server`)|
> L137: Use Rapid-MLX as a local backend for agents, apps, or your own code. If a

## 星数曲线

```mermaid
xychart-beta
    title "raullenchai/Rapid-MLX 星数(近 26 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 4177 --> 4311
    line [4188, 4190, 4192, 4191, 4199, 4208, 4218, 4226, 4231, 4236, 4241, 4245, 4255, 4259, 4261, 4262, 4265, 4267, 4268, 4271, 4274, 4275, 4282, 4286, 4294, 4300]
```

2026-11-27 4,188 → 2026-12-26 4,300（+112）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a311c3a972d9` · [字段定义](../../DATASET.md)*
