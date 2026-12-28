# AQBot-Desktop/AQBot

⭐ 969 · Rust · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/AQBot-Desktop/AQBot) · [官网](https://app.aqbot.top) · 组织维护 · 中文 README

**本地优先的跨平台桌面 AI 工作台：对话、Agent、知识库与本地 API 网关**

基于 Tauri 的桌面 AI 客户端，统一多服务商对话、ACP Agent 工作台、本地知识库（sqlite-vec）、MCP 工具与本地 API 网关。对话侧支持流式回复、分支、多模型并行；Agent 侧提供内置对话 Agent 与通过 Agent Client Protocol 接入 Codex、Claude Agent 等外部编程 Agent 的工作台；网关暴露 OpenAI/Claude/Gemini 兼容接口供其他客户端接入。数据与 API Key 保留本机并加密。各平台提供安装包下载，macOS 版已签名公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多服务商对话与任意 OpenAI 兼容端点接入，支持自定义 Base URL 与代理规则
- ACP Agent 工作台，可从 Registry 添加 Codex、Claude Agent、Gemini CLI 等 Agent
- 本地 API 网关暴露 OpenAI Chat Completions、Claude/Gemini 原生接口
- 本地知识库（sqlite-vec）、MCP 工具与 AES-256 本地密钥加密

## 适用场景

- 在桌面端统一管理多家模型服务商的对话与密钥
- 在选定工作目录中让 Agent 读写文件、执行命令、分析代码
- 本地网关为 Claude Code 等客户端模板提供接入点
- 用 sqlite-vec 对私有文档建本地知识库并检索

## 场景标签

`AI 助手` `编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L5: AQBot 是一款本地优先的桌面 AI 工作台，统一多服务商对话、ACP Agent、知识库、MCP 工具与 API 网关，并将应用数据和用户文件保留在本机掌控之中。
> L40: - **两种 Agent 使用方式** — AQBot 同时提供对话模块内置 Agent 与独立 ACP Agent 工作台；前者使用用户配置的服务商 API，后者连接 ACP 兼容的外部 Agent 进程，可按模型来源和工作流自
> L81: - **本地网关** — 从桌面应用暴露 OpenAI Chat Completions、OpenAI Responses、Claude 原生和 Gemini 原生接口。

## 星数曲线

```mermaid
xychart-beta
    title "AQBot-Desktop/AQBot 星数(近 21 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 924 --> 973
    line [928, 934, 945, 949, 951, 955, 954, 955, 960, 961, 962, 963, 961, 963, 964, 965, 966, 969, 968, 969, 969]
```

2026-11-29 928 → 2026-12-28 969（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `5729cd5d7b0f` · [字段定义](../../DATASET.md)*
