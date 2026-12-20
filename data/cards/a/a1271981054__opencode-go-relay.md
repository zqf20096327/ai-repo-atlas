# a1271981054/opencode-go-relay

⭐ 4 · Python · MIT · 推送 2026-11-21 · [GitHub](https://github.com/a1271981054/opencode-go-relay) · 个人维护 · 中文 README

**给 OpenAI/Anthropic 兼容客户端接入 OpenCode Go 的本机补头中转**

单文件 Python 中转脚本，在本机起一个 OpenAI 兼容接口，为转发到 OpenCode Go 推理网关的请求补上网关强制要求的 x-opencode-session 头，解决多数客户端无法自定义请求头的问题。支持 SSE 流式透传、按对话哈希稳定 session 以命中 prompt 缓存、Authorization 透传不落日志、OpenAI Chat/Responses、Anthropic Messages、Gemini 路径映射。纯标准库无依赖，仅监听 127.0.0.1，无鉴权。非 OpenCode 官方验证客户端，需自备订阅 Go workspace 的 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 补 x-opencode-session 头并转发，兼容仅有 base URL + Key 的客户端
- OpenAI Chat/Responses、Anthropic Messages、Gemini 路径均可映射
- SSE 逐块流式透传，session 稳定以命中网关 prompt 缓存
- Key 原样透传不落地，日志不含 Key 与请求体

## 适用场景

- 在 WorkBuddy/Cherry Studio/LobeChat 里直接使用 OpenCode Go 订阅的模型
- 让 Claude Code 类 Anthropic 协议客户端走本地中转调用 Go 模型
- 在自己的脚本里以 OpenAI 兼容接口调用 Go 的 31 个模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: 让 **OpenCode Go** 的模型能在任意 OpenAI / Anthropic 兼容客户端里直接用 —— WorkBuddy、Cherry Studio、LobeChat、NextChat、Open WebUI、你自己的脚
> L27: 而大多数客户端的「添加模型」只有两个格子：接口地址 + API Key，没有填请求头的地方。于是这个中转在本机起一个 OpenAI 兼容接口，补上这个头再转发：

## 星数曲线

```mermaid
xychart-beta
    title "a1271981054/opencode-go-relay 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `bc19caf02237` · [字段定义](../../DATASET.md)*
