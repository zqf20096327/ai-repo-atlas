# ShaerWare/cli-openai-bridge

⭐ 5 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ShaerWare/cli-openai-bridge) · [官网](https://ai-sekretar24.ru/) · 个人维护

**把 Claude Code/Gemini CLI 等封装为 OpenAI 兼容 API 的桥接服务**

基于 FastAPI 的自托管桥接服务：将 Claude Code、Gemini CLI、Shell-GPT 三个 CLI 工具的调用封装为 OpenAI 兼容的 /v1/chat/completions REST 接口，支持流式输出（SSE）、function calling、vision 图像、conversation_id 会话管理与权限级别控制（chat/readonly/edit/full）。附带 Web 仪表盘、成本统计、请求队列、限流与缓存。部署方式为源码运行或 Docker。README 提示服务调用的是登录账号下的官方 CLI，需遵守对应服务条款，对外暴露须设置 BRIDGE_API_KEY。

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

- 将三个 CLI AI 工具统一暴露为 OpenAI 兼容 API（含流式与 function calling）
- 四级权限级别控制 CLI 本地操作范围
- 内置仪表盘、成本统计、按 provider 并发队列与限流
- 支持 Docker 部署，镜像内置 Claude Code 与 Gemini CLI

## 适用场景

- 把已登录的 CLI AI 工具接入任何 OpenAI 兼容客户端
- 为 Aider/Cursor/Continue 等编码助手配置后端
- 自托管一个多 provider 统一 API 服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **Transform CLI AI tools into a unified OpenAI-compatible API**
> L12: A versatile bridge that exposes CLI versions of AI models (Claude Code, Gemini CLI, Shell-GPT) as OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "ShaerWare/cli-openai-bridge 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-26 4 → 2026-12-31 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `14da587ca3a4` · [字段定义](../../DATASET.md)*
