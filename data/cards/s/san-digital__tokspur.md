# san-digital/tokspur

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/san-digital/tokspur) · [官网](https://tokspur.com) · 组织维护

**在 Apple silicon Mac 本地运行 Qwen 的推理服务器与工具**

tokspur 是 macOS 上本地运行 Qwen4 与 Flash-Next 模型的服务器程序，通过官方安装脚本部署，随模型下载 DFlash2 草稿模型以提升生成速度。提供 OpenAI Chat Completions/Responses、Anthropic Messages 及 stdio MCP 协议的本地 API，可接入 OpenCode、Codex CLI、Claude Code 等客户端；支持 KV 缓存复用、多 agent 共享前缀、SSD 检查点恢复、最多 3 条分支回复（live KV forking），并带 tokspur review 子命令对 DOCX 合同按策略核对后导出 Word 修订稿。要求 macOS 26+、32 GB 起统一内存。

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

- 本地 API 同时支持 OpenAI Chat Completions/Responses、Anthropic Messages 与 stdio MCP
- DFlash2 草稿模型加速生成，官方基准称 Qwen4 提升 8.1×
- live KV forking 可从同一对话点并行生成最多 3 条分支回复
- tokspur review 对 DOCX 合同做证据核对并导出 Word 修订稿

## 适用场景

- 在 Mac 本地为 OpenCode/Codex CLI 等编码 agent 提供模型后端
- 按自有政策审阅供应商合同并在 Word 中接受/拒绝建议修改
- 长对话中断后从 SSD 检查点恢复继续提问
- 对日文/中日韩文档切换专用 DFlash2 草稿变体

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L35: tokspur serve --drafter dflash2 --shared-prefix-cache
> L155: The server supports OpenAI Chat Completions and Responses, plus Anthropic Messages. For MCP tools, configure your 

## 星数曲线

```mermaid
xychart-beta
    title "san-digital/tokspur 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-26"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-11-27 29 → 2026-12-26 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2b5672b3b1b6` · [字段定义](../../DATASET.md)*
