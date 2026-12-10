# pranrichh/gemini-canvas-proxy

⭐ 40 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/pranrichh/gemini-canvas-proxy) · [官网](https://github.com/pranrichh/gemini-canvas-proxy) · 个人维护

**将免费 Gemini Canvas 会话转为本地 OpenAI 兼容端点**

通过 Chrome 扩展与本地代理把 Gemini Canvas 会话封装为 OpenAI 兼容的本地 API（127.0.0.1:8765/v1），任何 OpenAI 客户端指向该端点并用生成的 token 鉴权即可调用。支持 chat completions、tool calling、多模态输入与图像生成，默认仅回环监听并使用 Bearer 认证；通过 MessageChannel 桥接而非 WebSocket。提供 setup.sh 源码安装与 Docker Compose（含 noVNC）两种运行方式。README 提示在 Canvas 外使用凭据可能违反 Google 服务条款。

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

- 将 Gemini Canvas 会话转换为本地 OpenAI 兼容端点
- 支持 tool calling、多模态输入与图像生成
- 提供 Chrome 扩展 + 本地代理与 Docker Compose（noVNC）两种运行方式
- Bearer 认证、默认仅回环监听

## 适用场景

- 让 OpenAI SDK 客户端调用 Gemini Canvas 会话
- 接入 Hermes Agent、OpenClaw、Opencode 等兼容工具
- 本地开发环境中免费使用 Gemini 模型能力

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Turns a free Gemini Canvas session into a local OpenAI-compatible endpoint at `http://127.0.0.1:8765/v1`. Point any 
> L32: - Compatible with Hermes Agent, OpenClaw, Opencode, OMP, the OpenAI SDK, curl

## 星数曲线

```mermaid
xychart-beta
    title "pranrichh/gemini-canvas-proxy 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-14", "2026-11-25", "2026-12-07", "2026-12-10"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 40, 40]
```

2026-11-11 37 → 2026-12-10 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `292350dd3729` · [字段定义](../../DATASET.md)*
