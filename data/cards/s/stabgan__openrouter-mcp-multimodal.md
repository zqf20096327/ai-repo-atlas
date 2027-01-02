# stabgan/openrouter-mcp-multimodal

⭐ 107 · TypeScript · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/stabgan/openrouter-mcp-multimodal) · [官网](https://www.npmjs.com/package/@stabgan/openrouter-mcp-multimodal) · 个人维护

**给 MCP 客户端用户接入 OpenRouter 多模态能力的 MCP 服务器**

基于 Bun 的轻量 MCP 服务器，通过 OpenRouter API 提供 19 个沙箱工具，覆盖聊天、图像/音频/视频分析与生成、语音转文字、嵌入、重排与决策类调用。需要 Bun 1.4+ 与 OpenRouter API key；提供路径沙箱、SSRF 防护、会话消费预算等安全机制；支持 bunx/bun 全局/uvx/Docker/源码多种安装方式，无运行时依赖，中位启动约 17 ms。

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

- 19 个沙箱化 MCP 工具：聊天、视觉、音频、视频、语音、嵌入、重排、决策
- 路径沙箱、SSRF 防护与会话消费预算（OPENROUTER_SESSION_BUDGET_USD）
- 多种安装途径：bunx/bun/uvx/Docker Hub/GHCR/源码/MCP Registry
- ~17 ms 中位启动，零运行时依赖，磁盘缓存模型目录

## 适用场景

- 在 Claude Desktop/Cursor/VS Code 等 MCP 客户端中调用 700+ 模型
- 通过统一 MCP 接口做图像/音频/视频分析与生成
- 用嵌入与重排工具配合检索流水线

## 场景标签

 · 领域:LLM 基础设施/MCP 工具

## 证据(README 行号)

> L5:  Lean MCP server on Bun for OpenRouter — 19 sandboxed tools for chat, vision, audio, video, speech, embeddings, rera
> L22: bunx @stabgan/openrouter-mcp-multimodal

## 星数曲线

```mermaid
xychart-beta
    title "stabgan/openrouter-mcp-multimodal 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 104 --> 108
    line [105, 106, 105, 106, 107, 107]
```

2026-12-04 105 → 2027-01-02 107（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `86803d8c84e9` · [字段定义](../../DATASET.md)*
