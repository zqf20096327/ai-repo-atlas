# san-digital/tokspur

⭐ 30 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/san-digital/tokspur) · [官网](https://tokspur.com) · 组织维护

**在 Apple silicon Mac 上本地运行 Qwen 的推理服务器**

面向 macOS 的本地 LLM 运行工具：下载并伺服 Qwen4（32 GB 内存起）与 Flash-Next（128 GB 起）模型，通过 DFlash2 投机解码、共享前缀缓存、KV 分叉与 SSD 检查点管理长上下文与多 agent 场景。服务器暴露 OpenAI Chat Completions/Responses、Anthropic Messages 与 stdio MCP 三种接口，供 OpenCode、Codex CLI、Claude Code、Cline 等客户端接入；另含 tokspur review 子命令，读取 Word/PDF 文档并按 references/ 中的政策生成带修订追踪的 docx。仅支持 macOS 26 及以上。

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

- 本地运行 Qwen4-35B-A3B 与 Flash-Next，按 Mac 内存自动选型
- DFlash2 投机解码与共享前缀缓存，改问句时从已存 512-token 边界续读
- 提供 OpenAI/Anthropic 兼容 API 与本地 stdio MCP 工具
- tokspur review 输出带 track changes 与证据清单的 docx 审阅结果

## 适用场景

- 在 Mac 上为编码 agent（OpenCode/Codex CLI）提供本地模型后端
- 断网环境下离线运行模型
- 按自有政策审阅合同并导出 Word 修订稿
- 多个 agent 共享同一批文件时的本地推理服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L6: **Run Qwen4 on a 32 GB Mac or the full 177B Flash-Next model on 128 GB.** Both run locally on Apple silicon with no 
> L155: The server supports OpenAI Chat Completions and Responses, plus Anthropic Messages. For MCP tools, configure your 
> L159: |OpenCode, Cline, Aider and Chat Completions clients|`http://127.0.0.1:18081/v1`|`/v1/chat/completions`|

## 星数曲线

```mermaid
xychart-beta
    title "san-digital/tokspur 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-30 30 → 2026-12-29 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c59ccf48e143` · [字段定义](../../DATASET.md)*
