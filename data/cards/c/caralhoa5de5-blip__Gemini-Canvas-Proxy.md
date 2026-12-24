# caralhoa5de5-blip/Gemini-Canvas-Proxy

⭐ 49 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/caralhoa5de5-blip/Gemini-Canvas-Proxy) · 个人维护

**把免费 Gemini Canvas 会话转为本地 OpenAI 兼容 API 端点**

通过 Chrome 扩展与 Native Messaging 桥接，将 gemini.google.com 的 Canvas 会话封装为本地 OpenAI 兼容端点（127.0.0.1:8765/v1），任何 OpenAI 客户端可用生成的 token 作为密钥接入。支持工具调用、多模态输入与图像生成，默认仅回环访问并使用 Bearer 认证；采用 MessageChannel 桥而非 WebSocket。README 注明在 Canvas 之外使用凭据可能违反 Google 服务条款。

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

- 本地 OpenAI 兼容端点（127.0.0.1:8765/v1）
- 支持工具调用、多模态输入与图像生成
- 兼容 OpenAI SDK、curl 及多款 agent 工具
- Bearer 认证 + 仅回环访问

## 适用场景

- 让支持 OpenAI 接口的客户端接入免费 Gemini 会话
- 为本地 agent 工具提供带工具调用的聊天补全端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Gemini Canvas Proxy turns a free Gemini Canvas session into a local OpenAI-compatible endpoint at `http://127.0.0.1:
> L14: - Compatible with Hermes Agent, OpenClaw, Opencode, OMP, the OpenAI SDK, curl

## 星数曲线

```mermaid
xychart-beta
    title "caralhoa5de5-blip/Gemini-Canvas-Proxy 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 52
    line [13, 12, 41, 48, 49]
```

2026-12-17 13 → 2026-12-24 49（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `679a52b9e0ba` · [字段定义](../../DATASET.md)*
