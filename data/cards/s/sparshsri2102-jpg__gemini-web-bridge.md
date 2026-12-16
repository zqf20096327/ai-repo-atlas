# sparshsri2102-jpg/gemini-web-bridge

⭐ 3 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/sparshsri2102-jpg/gemini-web-bridge) · [官网](https://github.com/sparshsri2102-jpg/gemini-web-bridge) · 个人维护

**把 Gemini Web 订阅额度接入编码 Agent 的本地桥接 API**

本地桥接服务，将用户已登录的 Gemini Web 会话转换为 OpenAI 兼容 HTTP 端点（127.0.0.1:8083）与 MCP 服务器，使 OpenCode、Cline、Continue 等编码 Agent 能调用订阅内模型。通过导入浏览器 Cookie 池获得授权，支持流式输出、工具调用与 strict_model 防降级；提供 install.sh 一键安装、Docker 部署与离线测试。README 声明该项目自动化消费级 Web 应用，可能违反 Google 服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Gemini Web 订阅会话转为本地 OpenAI 兼容端点 + MCP 服务器
- Gemini Web 与 AI Studio 两个额度池可在同一 Agent 中并存切换
- strict_model 防静默降级，模型被替换时返回 429
- 支持流式、工具调用、reasoning_content

## 适用场景

- 在编码 Agent 中使用订阅包含的 Gemini 模型而非另付 API 费用
- 促销版 Google AI Pro 额度在 API 客户端被拒时通过桥接使用
- Gemini Web 与 AI Studio 免费额度互相补位避免限流

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: Your Gemini quota doesn't have to live only in the Gemini app and AI Studio tabs. This repo **extends your usable q
> L72: |**OpenAI-compatible HTTP** — `http://127.0.0.1:8083/v1`|OpenCode, Cline/Roo, Continue, Cherry Studio, Open WebUI, 
> L73: |**MCP server** — zero-dependency Python, stdio|Claude Desktop, Cursor, Zed, MCP agents|`mcp/` — tools: `gemini_cha

## 星数曲线

```mermaid
xychart-beta
    title "sparshsri2102-jpg/gemini-web-bridge 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `dd217ba12706` · [字段定义](../../DATASET.md)*
