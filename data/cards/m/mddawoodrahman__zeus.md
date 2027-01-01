# mddawoodrahman/zeus

⭐ 14 · JavaScript · MIT · 推送 2026-11-25 · [GitHub](https://github.com/mddawoodrahman/zeus) · [官网](https://chromewebstore.google.com/detail/zeus-%E2%80%94-prompt-enhancement/nejhojapbopmedoagaimcdmgekjnkoal) · 个人维护

**为 AI 聊天平台用户一键改写与优化提示词的 Chrome 扩展**

Manifest V3 Chrome 扩展，在支持的 AI 聊天网页内对用户草稿提示词进行结构化重写，保留原意并按清晰度与执行质量重组，随后路由到云端或本地 LLM 提供商。机制上采用前后台进程隔离架构，API key 仅存于本地，发送前做 7 层正则凭据/PII 脱敏替换，附带 Copilot 式逐词内联补全（Tab 接受）、Myers 词级 diff 可视化、会话历史与模板库。支持意图路由的自动模式与多级 fallback。要求 Node.js >=18 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多提供商支持：Gemini、OpenAI、Claude、OpenRouter 与本地 Ollama
- 客户端 PII/凭据脱敏与分区存储，明文密钥不跨 IPC 边界
- Copilot 式内联 ghost text 逐词流式补全（Tab 接受）
- 意图语义路由 Smart Auto Mode 与提供商 fallback 级联

## 适用场景

- 在 ChatGPT/Claude/Gemini 等网页里一键改写草稿提示词
- 用本地 Ollama 模型离线处理提示词增强
- 需要在提示词发送前脱敏 API key 与 PII 的工作流
- 用 diff 视图对比原提示词与增强后的差异

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Zeus is a Manifest V3 Chrome extension that optimizes user prompts directly inside supported AI chat applications. I
> L28: - **Multi-Provider Cloud & Local Support**: Native integration with Google Gemini, OpenAI, Anthropic Claude, OpenRo

## 星数曲线

```mermaid
xychart-beta
    title "mddawoodrahman/zeus 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0ece26100d4a` · [字段定义](../../DATASET.md)*
