# c1660181647-hash/freecode2api

⭐ 18 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/c1660181647-hash/freecode2api) · 个人维护 · 中文 README

**把 freecode.sh 转成 OpenAI 兼容 API 的多账号 Cookie 网关**

基于 FastAPI 的代理网关，将 freecode.sh 网页服务封装为 OpenAI 兼容的 /v1/chat/completions 与 /v1/responses 接口，供任意 OpenAI SDK 客户端与 Agent 工具（DeepSeek Harness、Cline、Codex CLI 等）接入。关键机制包括：<<<RELAY>>> 纯文本工具调用桥接、超 16k 提示词自动分片、单账号 FIFO 排队、多账号 Cookie 池保活与自动轮询、后台模型映射，并附 Web 管理面板与 Chrome Cookie 获取扩展。README 明确该项目与 freecode.sh 无隶属关系，仅供个人学习研究，警告勿路由私有代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双协议 OpenAI 兼容接口：/v1/chat/completions 与 /v1/responses，支持流式 SSE 与工具调用
- >16k 字符提示词自动无损分片（默认 24 段，可配 48 段）
- 多账号 Cookie 池：扩展一键推送、定时保活、存储自动清理与账号轮询切换
- Web 管理面板含账号池、调用日志、API Keys 管理与在线对话

## 适用场景

- 给 Cline/Codex CLI 等编码 Agent 接入 freecode.sh 上游模型
- 管理多个 freecode.sh 账号并统一以 OpenAI API 方式调用
- 在本地通过管理面板在线对话和排查调用日志

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 将 **`freecode.sh`** 转换为标准 **OpenAI 兼容 API**（同时支持 `/v1/chat/completions` 与 `/v1/responses`）的轻量级多账号 Cookie + WebSocket
> L54: - **双协议 OpenAI 兼容**

## 星数曲线

```mermaid
xychart-beta
    title "c1660181647-hash/freecode2api 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 19
    line [4, 8, 12, 18, 18]
```

2026-12-26 4 → 2027-01-02 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `843d3b182f5a` · [字段定义](../../DATASET.md)*
