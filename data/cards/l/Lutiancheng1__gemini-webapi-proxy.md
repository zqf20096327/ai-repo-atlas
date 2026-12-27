# Lutiancheng1/gemini-webapi-proxy

⭐ 17 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Lutiancheng1/gemini-webapi-proxy) · [官网](https://github.com/Lutiancheng1/gemini-webapi-proxy/tree/main/docs) · 个人维护 · 中文 README

**面向 OpenAI 客户端的 Gemini Web 反代网关，无需 API key**

基于 FastAPI 的反向工程网关，将浏览器登录的 Gemini Web 会话转换为 OpenAI 兼容 API：聊天（SSE 流式）、图像生成/编辑、Veo 视频生成、Lyria 音乐生成、Deep Research、搜索与 Canvas、多模态文件输入。通过 Cookie 认证替代官方付费 API key，提供多账号 Cookie 池（round-robin/priority 轮询 + 熔断冷却）与 Web 管理控制台。依赖 Python 3.11+ 与 Node.js 18+（BotGuard sidecar），支持源码/venv/Docker 部署。需遵守 Google 服务条款，项目与 Google 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：任意 OpenAI 客户端改 base_url 即可接入，无需 API key
- 覆盖聊天、图像生成/编辑、Veo 视频、Lyria 音乐、Deep Research、Search/Canvas
- 多账号 Cookie 池：round-robin/priority 故障转移与熔断冷却（1053/429/auth 错误）
- 内置 Web 管理控制台 /admin/ui，支持 Cookie 热重载与多模态 playground

## 适用场景

- 把已有 Gemini Web 浏览器会话接入 Cherry Studio、LobeChat、ChatBox 等客户端
- 在不使用付费官方 API key 的情况下调用 Gemini 多模态生成能力
- 管理多个 Google 账号的配额轮换与故障转移
- 需要视频、音乐、Deep Research 等完整 Gemini Web 功能集的自动化脚本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **OpenAI-compatible all-in-one reverse-engineered gateway to Google Gemini Web (Chat, Image/Edit/GIF, Veo Video, Lyr
> L4: Drop-in `base_url` replacement for any OpenAI client — **no API key, reuses your browser login**.
> L35: - **One server, every OpenAI client.** Point OpenAI Python SDK, Cherry Studio,
> L37:  `http://localhost:4982/openai`.

## 星数曲线

```mermaid
xychart-beta
    title "Lutiancheng1/gemini-webapi-proxy 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 14, 15, 17, 17]
```

2026-11-28 11 → 2026-12-27 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `952bd747dbf5` · [字段定义](../../DATASET.md)*
