# Zhengyuuuui/doubao2api

⭐ 9 · Python · 推送 2026-12-27 · [GitHub](https://github.com/Zhengyuuuui/doubao2api) · 个人维护 · 中文 README

**开发者可本地部署的豆包网页协议 API 网关，兼容 OpenAI/Anthropic 协议**

一个本地运行的 FastAPI 网关，封装豆包网页/工作模式接口为标准 OpenAI / Anthropic / Responses 兼容 API。核心机制：多账号 Cookie 号池（会话粘性调度、冷却、故障转移、自动保活签到）；豆包无原生 function calling，网关用提示词协议+输出拦截桥接工具调用；另提供图片识图上传、内置 MCP Server、官方豆包 CLI 的本地执行端点与管理控制台。依赖用户提供豆包账号 Cookie，运行需 Python 与 requirements.txt 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI / Anthropic / Responses 三协议兼容端点，支持流式
- 工具调用桥：提示词协议+流式拦截，把豆包输出解析为 tool_calls/tool_use
- 多账号 Cookie 号池：粘性调度、冷却、故障转移、保活与签到
- 内置 MCP Server 与豆包 CLI 本地执行端点 /v1/local/*

## 适用场景

- 让支持 OpenAI API 的客户端接入豆包账号
- 为 agent/IDE 提供豆包模型的工具调用与本地文件操作能力
- 管理多个豆包账号的号池调度与保活

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: 一个本地运行的 FastAPI 网关：把豆包的对话接口封装成标准 OpenAI / Anthropic 兼容 API，单进程同时提供 **号池对话**、**协议兼容层**、**豆包 CLI 本地执行**、**浏览器多模态反代** 和
> L15: - **协议兼容**：OpenAI Chat Completions、Anthropic `/v1/messages`、OpenAI Responses `/v1/responses`

## 星数曲线

```mermaid
xychart-beta
    title "Zhengyuuuui/doubao2api 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 8, 9, 9]
```

2026-12-21 3 → 2027-01-02 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `f64093ce8897` · [字段定义](../../DATASET.md)*
