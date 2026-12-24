# vibheksoni/t3router

⭐ 79 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/vibheksoni/t3router) · 个人维护

**终端使用 t3.chat 的 Rust 客户端：接入 51+ 模型并跟踪用量**

Rust 库与终端 CLI，通过浏览器 Cookie 认证访问付费 t3.chat 订阅账户：发送聊天（含 SSE 流式输出）、管理多轮对话与持久化会话、生成并下载图片、查询余额/订阅/计费与模型状态基准，逐请求度量扣除的积分。依赖 Chrome 136 TLS 模拟绕过指纹检测，动态解析 t3.chat JS 包发现模型。仅支持付费账户，Cookie 过期需手动更新，作者提示存在速率限制与账户风险。附 pi-t3chat 扩展将模型接入 Pi 编码代理的 OpenAI 兼容接口。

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

- 51+ 模型的终端聊天与 SSE 流式输出
- send_with_credits() 逐请求度量积分扣除
- tRPC 拉取余额、订阅、计费、模型状态与基准
- pi-t3chat 扩展提供 OpenAI 兼容接口与工具调用

## 适用场景

- 在终端直接与 Claude/GPT/Gemini 等模型对话
- 跟踪 t3.chat 订阅的积分消耗与账单
- 把 t3.chat 模型接入 Pi 编码代理的工具调用流程

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Rust library that lets you use t3.chat from your terminal and integrate it into your programs.
> L13: So I built this library. It uses your t3.chat cookies to authenticate and lets you chat with any model, manage conv
> L32: - **Interactive CLI** - `cargo run --bin t3chat` for a terminal REPL with `/help`, `/new`, `/resume`, `/save`, `/mo

## 星数曲线

```mermaid
xychart-beta
    title "vibheksoni/t3router 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-23", "2026-12-24"]
    y-axis "stars" 77 --> 80
    line [78, 79, 79]
```

2026-11-25 78 → 2026-12-24 79（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ef6bf60a0f12` · [字段定义](../../DATASET.md)*
