# vishcrv/templlm

⭐ 18 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vishcrv/templlm) · [官网](https://www.npmjs.com/package/templlm) · 个人维护

**终端 CLI 与本地 REST API 复用已登录浏览器调用 ChatGPT/Claude**

一个 npm 包，把用户已登录 chatgpt.com 和 claude.ai 的 Chrome 会话通过 Playwright 自动化，封装为本机 CLI 与 localhost REST API（含 SSE 流式），无需 API key 与计费设置。提供命名会话（跨重启保持对话）、并行访问两个站点、从站点响应读取真实账户配额。仅监听 127.0.0.1。README 明确声明非 OpenAI/Anthropic 官方产品，仅用于教育、实验与个人用途，单站点单标签页，吞吐受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 一次性提问、交互式聊天与本地 REST API 三种调用形态
- 命名 session 机制：每站点保持独立对话，跨重启存活
- 读取账户真实配额（Claude 5小时/周窗口、ChatGPT 各功能配额）
- 同时驱动 ChatGPT 与 Claude 两个标签页并行应答

## 适用场景

- 在终端里一条命令调用已登录账号的 ChatGPT 或 Claude
- 个人脚本和原型需要 LLM 调用但不想配置 API 计费
- 对同一问题并行对比 ChatGPT 与 Claude 的回答
- 多个项目通过命名会话各自维持独立对话上下文

## 场景标签

`浏览器自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L34: **templlm is a ChatGPT CLI, a Claude CLI, and a local ChatGPT/Claude REST API in one npm package.** It runs a small
> L37: your terminal / your app  →  localhost:8000  →  templlm  →  Chrome (your logins)  →  ChatGPT · Claude

## 星数曲线

```mermaid
xychart-beta
    title "vishcrv/templlm 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5b4dadec2b72` · [字段定义](../../DATASET.md)*
