# etherfunlab/eros-engine

⭐ 80 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/etherfunlab/eros-engine) · [官网](https://eros.etherfun.xyz) · 个人维护 · 中文 README

**AI 陪伴应用的 Rust 有状态核心引擎**

以 Rust 编写的 AI 伴侣引擎，提供跨会话持久记忆（事实层与关系叙事层）、六维关系亲密度模型、角色决策引擎和用户画像管道，覆盖聊天（SSE 流式）、语音打断、群聊、约会与模拟世界等路径。供开发者以库形式嵌入 Rust 服务，或以 Docker 镜像运行 HTTP API 服务器，依赖 Postgres 16+（pgvector）与 OpenRouter API key；官方 Web 客户端闭源，需自带 UI。AGPL-3.0 许可，可联系作者商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两层记忆系统：稳定事实与关系弧线、日期化事件、周年回归的日志
- 六维亲密度随交互分级变化并随时间衰减，影响语气与是否回复
- 完整聊天路径：SSE 流式、图像理解/生成、按任务选模型与回退
- BYOK/BYOC：终端用户自带端点与密钥，或按请求携带角色卡

## 适用场景

- 为 AI 陪伴产品构建有状态后端核心
- 开发需要长期记忆的角色扮演/日志/教练/导师类应用
- 部署多人格群聊与模拟社交世界的服务
- 让终端用户自带模型端点与密钥运行陪伴服务

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L31: This is not a generic agent framework. It is the stateful core for products where one persona gets to know the same
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a
> L42: Four crates keep domain logic, model access, persistence, and the HTTP service separate. Run `eros-engine-server` a

## 星数曲线

```mermaid
xychart-beta
    title "etherfunlab/eros-engine 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-03", "2026-12-10", "2026-12-19", "2026-12-21"]
    y-axis "stars" 77 --> 81
    line [79, 78, 79, 80, 80]
```

2026-11-22 79 → 2026-12-21 80（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6f5ab268bd76` · [字段定义](../../DATASET.md)*
