# stabgan/openrouter-mcp-multimodal

⭐ 106 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/stabgan/openrouter-mcp-multimodal) · [官网](https://www.npmjs.com/package/@stabgan/openrouter-mcp-multimodal) · 个人维护

**给 MCP 客户端接入 OpenRouter 多模态工具的服务器**

基于 Bun 的 MCP 服务器，通过 OpenRouter API 提供 19 个沙箱化工具，覆盖聊天、图像/音频/视频分析与生成、语音转文字、嵌入、重排与决策。启动约 17 ms，运行时零依赖，采用 stdio JSON-RPC 传输。面向使用 MCP 客户端（Claude Desktop、Cursor、VS Code、Windsurf）的用户。包含路径沙箱、SSRF 防护、密钥文件拒绝读取、会话消费预算等安全机制，发布物带 OIDC 信任发布与 cosign 签名。要求 Bun 1.4+ 与 OpenRouter API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个沙箱化工具：聊天、视觉、音频、视频、语音、嵌入、重排与决策
- 约 17 ms 启动、零运行时依赖，Bun 打包（56 KB 入口 + 懒加载分块）
- 路径沙箱、SSRF 防护、会话消费预算等安全机制
- 支持 bunx/bun/uvx/pipx/Docker/源码多种安装方式

## 适用场景

- 让 Claude Desktop 或 Cursor 等客户端调用 OpenRouter 上的 700+ 模型
- 在 MCP 环境中进行图像/音频/视频分析与生成、语音转文字
- 接入嵌入与重排工具构建检索流程
- 需要限制 API 消费预算的付费调用场景

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L5:  Lean MCP server on Bun for OpenRouter — 19 sandboxed tools for chat, vision, audio, video, speech, embeddings, rera
> L23: Add it to an MCP client:

## 星数曲线

```mermaid
xychart-beta
    title "stabgan/openrouter-mcp-multimodal 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-26", "2026-12-18"]
    y-axis "stars" 102 --> 106
    line [103, 104, 105, 105]
```

2026-11-19 103 → 2026-12-18 105（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `feeaa25a78c1` · [字段定义](../../DATASET.md)*
