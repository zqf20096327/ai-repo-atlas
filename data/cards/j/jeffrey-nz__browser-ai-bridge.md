# jeffrey-nz/browser-ai-bridge

⭐ 20 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jeffrey-nz/browser-ai-bridge) · 个人维护

**经本地 REST API 统一调用浏览器中已登录的各 AI 网页服务**

一个本地 REST API 服务器，通过 Playwright 经 Chrome DevTools Protocol 驱动真实浏览器中已登录的 AI 网页会话，把提示词输入对应标签页并返回生成的回答文本。支持 ChatGPT、Gemini、DeepSeek、Grok、Copilot、Kimi、Qwen、Mistral、Perplexity 等 13 个服务商，无需 API key。机制包括按服务商保持保温标签页、限速冷却、PROVIDER_TIERS 降级链、验证码检测与移交人工处理、会话管理与仪表盘。需要 Node.js ≥ 20、已安装 Chrome 及对应服务的浏览器登录态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个本地 REST API（POST /api/ask）统一调用 13 个 AI 网页服务，无需 API key
- Playwright + CDP 驱动已登录 Chrome 标签页，按服务商保温标签页（默认每商 3 个）
- 限速冷却与 PROVIDER_TIERS 降级链、验证码检测并通知人工处理
- 提供仪表盘（实时事件流、机器资源、各服务商状态）与 Node.js 客户端

## 适用场景

- 用统一的 HTTP 接口在多个已登录的 AI 网页服务间切换提问
- 不想申请各平台 API key、复用已有浏览器登录态的场景
- 脚本或应用中批量调用多家 AI 服务并做降级兜底

## 场景标签

`浏览器自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local REST API server that automates real browser sessions to interact with AI web interfaces. No API keys require
> L23: ## Supported providers
> L53: Your app → POST /api/ask → browser-ai-bridge

## 星数曲线

```mermaid
xychart-beta
    title "jeffrey-nz/browser-ai-bridge 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 21
    line [12, 13, 14, 15, 16, 17, 18, 19, 20, 20]
```

2026-12-07 12 → 2027-01-02 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `46277638fbb0` · [字段定义](../../DATASET.md)*
