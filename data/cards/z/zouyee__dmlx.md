# zouyee/dmlx

⭐ 63 · Zig · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/zouyee/dmlx) · 个人维护

**Apple Silicon 本地 LLM 推理运行时，服务编码 agent**

面向 Apple Silicon Mac 的本地推理运行时，以单个 Zig 自包含二进制提供 Metal GPU、ANE 与 CPU SME 三引擎异构执行，无 Python 与 libmlx 链接。支持无损投机解码（T=0 与 T>0）、8 槽 PrefixCache 前缀快照、SSD 分层 KV 与内存上限执行；通过 dmlx connect 一键为 Claude Code、Codex、Cline 等编码 agent 配置 OpenAI/Anthropic 兼容 API。提供脚本、Homebrew、GitHub Releases 与源码四种安装方式，仅支持 macOS Apple Silicon。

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

- 单个 6.9 MB Zig 自包含二进制，零 Python/libmlx 依赖
- Metal + ANE + CPU SME 三引擎异构卸载与无损投机解码（DFlash2/DSpine/MTP）
- 8 槽字节预算 PrefixCache 与磁盘快照，多轮 agent TTFT 缓解
- dmlx connect 一键接入 Claude Code/Codex/Cline 等编码 agent，兼容 OpenAI/Anthropic API

## 适用场景

- 在 Mac 上为本地编码 agent 提供低延迟推理后端
- 内存有限的 Mac 上运行大参数 MoE 模型
- 本地全双工语音+视觉实时 agent 场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Zero-MLX native Metal + ANE + CPU SME inference runtime for local AI agents on Apple Silicon.**
> L56: - **One-command harness wiring:** `dmlx connect --all --apply` configures **Claude Code**, **Codex** (`/v1/response

## 星数曲线

```mermaid
xychart-beta
    title "zouyee/dmlx 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-24"]
    y-axis "stars" 60 --> 64
    line [61, 62, 61, 62, 63, 63]
```

2026-11-25 61 → 2026-12-24 63（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `dd71250ea9e2` · [字段定义](../../DATASET.md)*
