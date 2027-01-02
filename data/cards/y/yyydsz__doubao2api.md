# yyydsz/doubao2api

⭐ 73 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yyydsz/doubao2api) · 个人维护 · 中文 README

**豆包工作模式转 OpenAI/Anthropic 兼容 API 的网关+号池面板**

Go 单二进制网关将豆包客户端「工作模式」协议封装为 OpenAI Chat、OpenAI Responses 与 Anthropic Messages 三种兼容接口，配合 FastAPI 管理面板实现账号 Cookie 导入、优先级号池调度、限流冷却、额度感知换号、每日签到与密钥用量统计。支持流式 SSE、看图、工具调用桥接、内置 MCP Server 及 23 个上游模型的思考强度后缀控制。使用需自备豆包账号 Cookie，面板默认绑定 127.0.0.1。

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

- 三协议统一适配（OpenAI Chat / Responses / Anthropic Messages）
- 优先级号池：会话粘性、限流冷却、额度用完自动换号、独立代理
- 工具调用桥接含流式畸形 JSON 多层修复，内置 MCP Server
- 面板支持账号管理、模型同步、请求日志与对话测试台

## 适用场景

- 让 Claude Code / Codex CLI 等客户端通过 OpenAI 兼容接口调用豆包工作模式模型
- 管理多个豆包账号做负载与额度调度
- 为团队签发独立 API Key 并统计各密钥用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将豆包客户端「工作模式」的 `/chat/completion` 协议封装为 OpenAI Chat / Responses & Anthropic 兼容网关**
> L60:     Clients["客户端 (OpenAI / Codex CLI / Claude Code / Cherry Studio)"] -->|"/v1/chat/completions · /v1/responses · /

## 星数曲线

```mermaid
xychart-beta
    title "yyydsz/doubao2api 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 34 --> 76
    line [37, 41, 44, 49, 50, 51, 52, 55, 57, 56, 58, 60, 61, 62, 64, 66, 68, 70, 73, 73]
```

2026-12-04 37 → 2027-01-02 73（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `c1d78dc4eb20` · [字段定义](../../DATASET.md)*
