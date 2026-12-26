# yonglanws/muse2api

⭐ 5 · Python · NOASSERTION · 推送 2026-11-22 · [GitHub](https://github.com/yonglanws/muse2api) · 个人维护 · 中文 README

**自托管反向代理网关：把 muse.ai 网页 Agent 变成 OpenAI 兼容 API**

自托管网页反代网关，对外提供 OpenAI 形状的 /v1/chat/completions、/v1/responses、/v1/images/generations、/v1/videos 接口，对内通过 muse.ai 网页端的原生 Noise 协议连接其 Agent。面向想让任意 OpenAI SDK、聊天客户端或 Agent 框架接入 muse.ai 的开发者。机制包括账号池与冷却/故障转移、按 API Key 的数据隔离、本地 tiktoken 计数、文件/附件上传、工具调用还原为标准 tool_calls、自带控制台。需自备 muse.ai 账号 Cookie；上游为非官方网页协议，冷启动较慢。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对外提供 chat/responses/images/videos 四类 OpenAI 兼容端点
- 纯协议驱动（Noise XX），提供无需 Chromium 的协议镜像
- 账号池、多账号并发与按 API Key 的数据隔离
- 自带控制台：账号池、API 密钥、请求日志与流量统计

## 适用场景

- 用现有 OpenAI SDK 代码直接接入 muse.ai 的 Agent
- 给 LobeChat、LibreChat、Open WebUI 等网页聊天前端提供后端
- 通过标准 API 调用文生图与文生视频并托管生成的媒体文件

## 场景标签

`图像生成` `视频生成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 把 muse.ai 网页里的 Agent，变成一个标准的 OpenAI API。
> L5: muse2api 是一个自托管的**网页反代网关**：对外提供 `/v1/chat/completions`、`/v1/responses`、`/v1/images/generations`、`/v1/videos` 这些标准的 O
> L7: 它不点浏览器、不往聊天框里粘贴提示词，而是直接使用 muse.ai 自己的会话、线程、附件、客户端工具和生图/生视频通道。任何 OpenAI SDK、聊天客户端或 Agent 框架，把 `base_url` 指过来就能用。

## 星数曲线

```mermaid
xychart-beta
    title "yonglanws/muse2api 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f1635fe701e6` · [字段定义](../../DATASET.md)*
