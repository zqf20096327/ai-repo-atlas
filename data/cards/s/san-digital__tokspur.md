# san-digital/tokspur

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/san-digital/tokspur) · [官网](https://tokspur.com) · 组织维护

**在 Apple silicon Mac 本地运行 Qwen 模型的推理服务器**

面向 Apple silicon Mac 的本地 LLM 推理服务器，运行 Qwen4-35B-A3B 与 Flash-Next 模型，提供 chat completions、responses、messages 原生协议端点与 stdio MCP 服务，供 Claude Code、Codex CLI 及编辑器客户端连接。机制上使用 DFlash2 投机解码（一次建议最多 7 个 token）、共享前缀缓存支持多 agent 共用代码库上下文、SSD checkpoint 跨重启恢复长前缀；附合同审查命令，将审查结果导出为带修订标记的 DOCX。要求 macOS 26+ 与至少 32 GB 统一内存，下载模型后可离线运行。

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

- DFlash2 投机解码，一次建议最多 7 个 token 由模型校验
- 百万 token 上下文与多 agent 共享前缀服务（--agents 4/8）
- 原生暴露 Claude Code /v1/messages、Codex /v1/responses 协议与 stdio MCP
- tokspur review 将合同审查导出为 DOCX 修订与证据清单

## 适用场景

- 让多个 coding agent 在本地服务器上共用同一代码库
- Mac 离线环境运行 Qwen 模型给编辑器补全/对话提供后端
- 按自有政策审查合同并生成带修订标记的 Word 文档
- 日文/中韩文档场景切换专用 DFlash2 drafter

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: Use Qwen with Claude Code, Codex CLI or your editor. Give several agents the same codebase, or check a contract agai
> L43: Leave the server running and connect your client in another terminal. DFlash2 suggests up to 7 tokens at once. Qwen
> L103: |Cline, OpenCode, Aider and Chat Completions clients|`http://127.0.0.1:18081/v1`|`/v1/chat/completions`|

## 星数曲线

```mermaid
xychart-beta
    title "san-digital/tokspur 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-29", "2026-12-19"]
    y-axis "stars" 25 --> 31
    line [26, 29, 30, 30]
```

2026-11-20 26 → 2026-12-19 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f3d02a88dd21` · [字段定义](../../DATASET.md)*
