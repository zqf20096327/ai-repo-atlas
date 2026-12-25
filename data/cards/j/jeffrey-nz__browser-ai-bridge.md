# jeffrey-nz/browser-ai-bridge

⭐ 17 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/jeffrey-nz/browser-ai-bridge) · 个人维护

**本地 REST API 网关：驱动已登录浏览器标签调用多家 AI 网页服务**

Node.js 编写的本地服务器，通过 Playwright 与 Chrome DevTools Protocol 自动化已登录的 AI 网页会话：向指定 provider 的标签页输入提示词，等待生成完成后返回完整回复文本。支持 ChatGPT、Gemini、DeepSeek、Grok、Copilot、Kimi、Qwen 等 11 个网页服务，提供会话管理、provider 分层降级、验证码检测与人手处理流程、模型/模式选择接口。需 Node.js ≥ 20 与 Chrome，登录态保存在独立 Chrome profile 中，首次运行有交互式配置向导。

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

- 通过 Playwright CDP 驱动已登录浏览器标签，无需 API key
- 支持 11 个 AI 网页服务，后 6 个共用 spec-driven 实现
- PROVIDER_TIERS 支持被限流时降级到另一 provider
- 内置 audit 命令对每个 provider 的 5 个自动化步骤做通过性检测

## 适用场景

- 在没有 API key 的环境下通过 HTTP 调用 ChatGPT/Gemini 等服务
- 为本地应用统一接入多家 AI 网页对话接口
- 复用已登录会话做多轮对话（session 管理）

## 场景标签

`浏览器自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A local REST API server that automates real browser sessions to interact with AI web interfaces. No API keys require
> L23: ## Supported providers

## 星数曲线

```mermaid
xychart-beta
    title "jeffrey-nz/browser-ai-bridge 星数(近 7 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 18
    line [12, 13, 14, 15, 16, 17, 17]
```

2026-12-07 12 → 2026-12-25 17（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f3947452b8fb` · [字段定义](../../DATASET.md)*
