# xiongmiaozai/doubao-local-api

⭐ 4 · 推送 2026-12-12 · [GitHub](https://github.com/xiongmiaozai/doubao-local-api) · 个人维护 · 中文 README

**把本机豆包 CLI 包装成 OpenAI 兼容的本地 API 服务**

一个 Node.js 编写的本地 HTTP 服务，将已登录的豆包 CLI 转换为只监听 127.0.0.1 的 OpenAI 兼容 API，支持 /v1/models 与 /v1/chat/completions（含 SSE 流式）。附网页控制台，可管理多个 API 密钥、查看 CLI 登录状态并做快速测试；通过会话 ID 续接多轮对话。依赖 Node.js 18+ 与已登录的豆包 CLI，零第三方依赖；请求串行执行，仅绑定回环地址。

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

- OpenAI SDK 兼容接口：baseURL 指向本地即可接入
- 网页控制台管理多个 API 密钥（生成/启停/删除）
- 会话 ID 续接多轮对话，支持 SSE 流式与推理强度设置
- 零第三方依赖，仅需 Node.js 18+

## 适用场景

- 让现有 OpenAI SDK 客户端直接调用本机豆包 CLI
- 本机多个工具共用一个带密钥管理的本地 LLM 接口
- 不想另接 DeepSeek API、直接用豆包账号内的 DeepSeek 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把本机已登录的 **豆包 CLI** 包装成一个只监听 `127.0.0.1` 的 OpenAI 兼容 HTTP 服务。零第三方依赖，只需要 Node.js 18+。
> L19: 默认 **API 地址（OpenAI SDK 的 `baseURL`）**：`http://127.0.0.1:8787/v1`

## 星数曲线

```mermaid
xychart-beta
    title "xiongmiaozai/doubao-local-api 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e0e77984d833` · [字段定义](../../DATASET.md)*
