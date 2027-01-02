# zouyee/dmlx

⭐ 69 · Zig · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护 · 中文 README

**Apple Silicon 上的单二进制本地 LLM 推理运行时与本地服务**

dmlx 是一个以 Zig 编写的原生推理运行时，单个 7.1 MB 二进制面向 macOS Apple Silicon，无 Python 运行时依赖。提供本地服务器（OpenAI / Anthropic / WebSocket Realtime 协议端点）、CLI（pull/serve/ask/status/doctor）、模型拉取与推测解码（DFlash2/DSpine/Dual-SAM）、两级前缀缓存与 KV 量化，并可通过 `dmlx connect` 自动配置已安装的编码 agent CLI（Claude Code、Codex、pi、OpenCode、dsh）。安装方式为 curl 脚本、Homebrew 或源码编译（Zig 0.16+）。README 附带与 Splash 1.9.1 的对照基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 7.1 MB 纯 Zig 二进制，零 Python/ML 运行时链接
- 本地服务器暴露 OpenAI / Anthropic / WS Realtime 协议端点
- dmlx connect 一条命令配置多个编码 agent CLI 的 provider
- 无损推测解码与 L1 RAM + L2 NVMe 两级前缀缓存

## 适用场景

- 在 Mac 本地运行大模型供编码 agent 调用
- 为已安装的编码 agent CLI 一键切换本地推理后端
- 在 Apple Silicon 上以 CLI 问答与诊断本地服务状态

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **Single `7.1 MB` native Metal 4 + ANE + CPU SME inference runtime for local AI agents on Apple Silicon.**
> L63: `dmlx connect` detects installed coding-agent CLIs, backs up existing settings, and configures their providers in o
> L27: dmlx serve -d     # start background server (auto-selects model, drafter & hardware tier)

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 60 --> 69
    line [61, 62, 63, 64, 67, 68, 68]
```

2026-12-04 61 → 2027-01-02 68（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `23ec7670c489` · [字段定义](../../DATASET.md)*
