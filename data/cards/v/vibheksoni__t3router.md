# vibheksoni/t3router

⭐ 79 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vibheksoni/t3router) · 个人维护

**终端里用 t3.chat 订阅调用 50+ AI 模型的 Rust 客户端**

面向已付费 t3.chat 订阅用户的 Rust 库与终端 CLI：用浏览器 Cookie 认证接入 t3.chat，可在命令行与 50+ 模型对话、流式输出、管理会话、统计积分扣费、查询账单与模型状态，并生成图片。通过 Chrome TLS 指纹模拟与动态解析 t3.chat JS 包发现模型；仅支持付费账号，Cookie 会过期，受速率限制约束，作者声明仅供技术演示。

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

- 51+ 模型经 t3.chat 接入，含 Claude/GPT/Gemini/Grok/DeepSeek/Qwen 等
- send_with_credits() 逐请求统计积分扣减，tRPC 获取账单与订阅信息
- SSE 流式输出与会话持久化到 ~/.t3router/session.json
- 交互式终端 REPL，支持 /model、/credits 等命令

## 适用场景

- 在终端里直接与 t3.chat 订阅内的各模型对话
- 跟踪每月订阅积分的具体扣减与用量
- 把 t3.chat 模型接入自己的 Rust 程序或 Pi 编码 agent

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Rust library that lets you use t3.chat from your terminal and integrate it into your programs.
> L13: So I built this library. It uses your t3.chat cookies to authenticate and lets you chat with any model, manage conv
> L19: - **51+ AI models** - Claude, GPT, Gemini, Grok, DeepSeek, Llama, Qwen, and stealth models

## 星数曲线

```mermaid
xychart-beta
    title "vibheksoni/t3router 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-23", "2026-12-27"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-11-28 78 → 2026-12-27 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4c2431cd5b3f` · [字段定义](../../DATASET.md)*
