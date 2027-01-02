# raullenchai/Rapid-MLX

⭐ 4,315 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/raullenchai/Rapid-MLX) · [官网](https://rapidmlx.com) · 个人维护

**Apple Silicon 上的本地 LLM 推理服务器，面向编码 agent**

基于 MLX 构建的 OpenAI/Anthropic 兼容推理服务器，提供 CLI 与桌面应用两种形态。`rapid-mlx launch` 一条命令为 Codex、Claude Code、OpenCode 等 agent 创建私有配置并启动本地服务；API 端点含 /v1/chat/completions、/v1/responses 与 /v1/messages。内置 27 个工具调用解析模块、continuous batching、radix 前缀缓存与 KV 量化缓存。仅支持 Apple Silicon（M 系列 Mac），Windows/Linux 桌面版尚不可用。Apache 2.0 许可，可通过安装脚本、Homebrew、pip 安装。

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

- OpenAI 与 Anthropic Messages 双协议本地端点，兼容客户端无需适配器
- 27 个工具调用解析模块，含自动检测回退
- continuous batching 与 radix 前缀缓存（关机落盘、启动恢复）
- 一条命令为七个编码 agent 创建隔离配置并启动服务

## 适用场景

- 在 Mac 上用本地模型运行 Claude Code/Codex 等编码 agent
- 为本地端点客户端（Aider/LangChain/自写脚本）提供 OpenAI 兼容后端
- 不想用终端时通过桌面应用在 Mac 上聊天与管理模型
- 在多模型间跑标准化基准并分享社区榜单

## 场景标签

`推理引擎` `编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L40:  Rapid-MLX is an open-source (Apache 2.0) OpenAI- and Anthropic-compatible LLM inference server for Apple Silicon, 
> L116: ||Rapid-MLX|oMLX|Ollama|LM Studio|mlx-lm (`mlx_lm.server`)|
> L137: Use Rapid-MLX as a local backend for agents, apps, or your own code. If a

## 星数曲线

```mermaid
xychart-beta
    title "raullenchai/Rapid-MLX 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4198 --> 4321
    line [4208, 4218, 4226, 4231, 4236, 4241, 4245, 4255, 4259, 4261, 4262, 4265, 4267, 4268, 4271, 4274, 4275, 4282, 4286, 4294, 4300, 4301, 4306, 4308, 4311, 4311]
```

2026-12-03 4,208 → 2027-01-02 4,311（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b02dfd35cccd` · [字段定义](../../DATASET.md)*
