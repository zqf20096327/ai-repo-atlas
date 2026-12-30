# yyydsz/doubao2api

⭐ 68 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/yyydsz/doubao2api) · 个人维护 · 中文 README

**把豆包工作模式封装为 OpenAI 兼容 API 的号池网关**

Go 单二进制网关，将豆包客户端「工作模式」的 /chat/completion 协议转换为 OpenAI 与 Anthropic 兼容接口，内置多账号 Cookie 号池（会话粘性、限流冷却、鉴权失败停用）、密钥分发与用量统计、每日自动签到与额度监控。另附 FastAPI 管理面板（8 个页签：账号/密钥/日志/测试台等）与内置 MCP Server（Bash/Read/Write/List 工具）。网关可从预编译包或源码获得；面板需 Python 3.10+；仅支持文本对话，Anthropic 路径暂不含 tool_use。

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

- OpenAI 与 Anthropic Messages 兼容接口（流式/非流式）
- 多账号号池调度：会话粘性、限流冷却、密钥级用量统计
- 内置 Streamable HTTP MCP Server（Bash/Read/Write/List）
- FastAPI 管理面板含账号管理、签到记录与对话测试台

## 适用场景

- 让只支持 OpenAI API 的客户端接入豆包工作模式
- 多账号轮询与额度监控管理
- 把豆包接入 Cursor/Claude Desktop 等 MCP 客户端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **将豆包客户端「工作模式」的 `/chat/completion` 协议封装为 OpenAI & Anthropic 兼容网关**
> L18: - **OpenAI 兼容接口**：`/v1/chat/completions`（流式 + 非流式，完整输出首帧 `role: assistant`、`model`、`system_fingerprint` 及 `stream_o
> L24: - **智能号池调度**：Cookie 账号池、会话粘性（Sticky TTL）、限流/过载自动冷却、鉴权失败自动停用、大请求滑动窗口预算，重启自动加载 `accounts.json`。

## 星数曲线

```mermaid
xychart-beta
    title "yyydsz/doubao2api 星数(近 21 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 22 --> 72
    line [26, 30, 35, 37, 41, 44, 49, 50, 51, 52, 55, 57, 56, 58, 60, 61, 62, 64, 66, 68, 68]
```

2026-12-01 26 → 2026-12-30 68（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `144693b1a6fe` · [字段定义](../../DATASET.md)*
