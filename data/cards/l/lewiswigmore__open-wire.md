# lewiswigmore/open-wire

⭐ 42 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/lewiswigmore/open-wire) · [官网](https://marketplace.visualstudio.com/items?itemName=lewiswigmore.open-wire) · 个人维护

**把 VS Code 已注册的语言模型以 OpenAI 兼容 REST API 暴露给本机调用者**

VS Code 扩展，基于官方 Language Model API（vscode.lm.selectChatModels）启动本地 HTTP 服务器，将 VS Code 中已注册的全部语言模型自动发现并通过 /v1/chat/completions、/v1/models 等 OpenAI 兼容端点提供，支持 SSE 流式、工具调用转发、服务端强制 JSON 模式（含恢复与修复重试）、图像输入与采样参数转发。默认开启 Bearer 认证、回环 CORS、限速；不可支持的参数按桶分类拒绝或报告而非静默忽略。图像输入需 VS Code 1.125+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现 VS Code Language Model API 注册的全部模型，无需配置
- 服务端强制 JSON mode：prose 恢复、schema 校验、有限修复重试，失败返回 502
- OpenAI 格式工具调用转发，含 XML <function_calls> 回退解析
- 参数分桶处理（honoured/forwarded/reported/rejected），经 /v1/capabilities 报告

## 适用场景

- 让本地 agent 通过 OpenAI 兼容接口调用 VS Code 中已登录的各提供商模型
- 为需要严格 JSON 输出的工作流提供 schema 校验与修复重试
- 作为 OpenClaw 等本地 agent 框架的自定义模型提供方

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Expose VS Code language models as an **OpenAI-compatible REST API** on localhost.
> L34: OpenWire is a thin adapter over VS Code's official Language Model API
> L171: Install from the VS Code Marketplace, or load the `.vsix` yourself. The server starts on `http://127.0.0.1:3030` a

## 星数曲线

```mermaid
xychart-beta
    title "lewiswigmore/open-wire 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-13 42 → 2026-12-12 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `fc1cd3314181` · [字段定义](../../DATASET.md)*
