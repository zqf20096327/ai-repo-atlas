# luciferfran/nan-mcp-server

⭐ 14 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/luciferfran/nan-mcp-server) · 个人维护

**给 MCP 客户端接入 NaN API 媒体工具的 MCP 服务器**

以 Node.js 实现的 MCP server，通过 stdio 将 NaN API（api.nan.builders）的媒体能力暴露为工具：flux-2-klein/qwen-image-2.1 图像生成与编辑、kokoro 语音合成、whisper 语音转写、qwen3-embedding 向量嵌入与 rerank 重排，另有配额与用量查询工具。面向使用 MCP 兼容客户端的用户，需 Node.js >= 18 与 NaN API key；输出文件保存至可配置目录。npm 分发，支持 npx 免安装运行，并提供 opencode/Claude Code/Codex/Pi/Cursor 等客户端的配置示例，README 附 API 速率与文件大小限制说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个工具：图像生成/编辑、TTS、STT、嵌入、重排、模型与用量查询
- 支持 opencode、Claude Code、Codex、Pi、Cursor、Windsurf、Zed 等 MCP 客户端
- npx 免安装运行，README 说明固定版本以防供应链风险
- 无 API key 时仍可启动并列出工具目录

## 适用场景

- 在 MCP 客户端中让 agent 生成和编辑图像
- 通过对话转写音频文件
- 为 RAG 流程调用嵌入与文档重排

## 场景标签

`图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L10: Servidor MCP (Model Context Protocol) que expone las herramientas de media de la API de NaN (`api.nan.builders`) pa
> L12: Al ser un estándar abierto, funciona con **opencode**, **Claude Code**, **Codex**, **Pi**, **Cursor**, **Windsurf**
> L18: |`generate_image`|Generar imagen desde texto|`flux-2-klein` (default) o `qwen-image-2.1`|

## 星数曲线

```mermaid
xychart-beta
    title "luciferfran/nan-mcp-server 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `07e90b6a59c4` · [字段定义](../../DATASET.md)*
