# san-digital/tokspur

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/san-digital/tokspur) · [官网](https://tokspur.com) · 组织维护

**Apple Silicon Mac 本地推理服务器：运行 Qwen 接入编码 Agent 与合同审查**

tokspur 是面向 macOS（Apple Silicon）的本地 LLM 推理服务器，通过 DFlash2 草稿机制与 Metal 后端运行 Qwen4-35B-A3B（32 GB 起步）与 177B Flash-Next（128 GB），按统一内存容量给出上下文档位（最高 1,048,576 tokens）。以 curl 安装脚本分发，提供 pull/serve/doctor/status 等子命令，模型下载后可离线运行。暴露 Chat Completions、/v1/responses、/v1/messages 与 stdio MCP 接口供客户端接入，另含带证据引用与 DOCX 修订输出的合同审查命令 review。README 基准数字均来自厂商自测或提交的运行记录。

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

- DFlash2 投机解码一次建议最多 7 tokens，并提供日文专用草稿检查点
- 支持 Claude Code、Codex CLI、Cline、Aider 等客户端协议及 stdio MCP
- review 命令读取 DOCX/PDF/文本，输出带引用、批注与修订跟踪的 DOCX
- 多 agent 共享前缀缓存与 SSD 检查点恢复（72,035-token 前缀 1.81 秒还原）

## 适用场景

- 在 Mac 上离线运行 Qwen 供 Claude Code/Codex 等编码 Agent 调用
- 按内部政策审查合同并生成可修订的 Word 文档
- 在 128 GB Mac 上处理百万 token 级长文档批量问答

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Use Qwen in Claude Code, Codex CLI or your editor. Ask about your codebase. Check a contract against your policies a
> L41: tokspur --model qwen4 pull --dflash2
> L107: |Cline, OpenCode, Aider and Chat Completions clients|`http://127.0.0.1:18081/v1`|`/v1/chat/completions`|

## 星数曲线

```mermaid
xychart-beta
    title "san-digital/tokspur 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-29", "2026-12-20"]
    y-axis "stars" 25 --> 31
    line [26, 29, 30, 30]
```

2026-11-21 26 → 2026-12-20 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c87a863b07aa` · [字段定义](../../DATASET.md)*
