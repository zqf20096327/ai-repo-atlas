# stufently/gpt-web-gateway

⭐ 21 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/stufently/gpt-web-gateway) · [官网](https://stufently.github.io/gpt-web-gateway/) · 个人维护

**把 ChatGPT 网页会话封装成 OpenAI 兼容 API 的自托管网关**

用 patchright（Playwright 的补丁分支）驱动真实 Chrome 浏览器操作 ChatGPT.com 网页，对外暴露 OpenAI 兼容的 REST 端点：chat completions、Responses 风格端点、图像生成与编辑、SSE 流式输出、多轮 conversation_id。提供 Docker 部署、远程登录 UI（支持 SSO/2FA）、Prometheus 指标、存活探针与自我修复。README 明确声明自动化 ChatGPT 网页违反 OpenAI 服务条款、可能导致账号封禁，需专用 Plus/Pro 账号；端点依赖非官方内部接口，随 ChatGPT 更新可能漂移。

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

- 以真实浏览器驱动 ChatGPT 网页，暴露 /v1/chat/completions、/v1/responses、图像生成/编辑端点
- thinking_mode 分级（instant/standard/extended/extra_high/pro）与 applied 回显、配额降级机制
- 远程登录 UI 流式截图，支持 SSO/2FA 完成无头服务器登录
- Prometheus 指标、请求队列 Retry-After、stuck 检测与浏览器自愈

## 适用场景

- 给已有 OpenAI SDK 的应用接入 ChatGPT 网页订阅会话
- 自托管环境生成与编辑图像并批量控制数量、比例、质量参数
- 需要 SSE 流式与多轮会话延续的客户端对接

## 场景标签

`模型网关` `浏览器自动化` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: OpenAI-compatible API gateway backed by the **ChatGPT.com web UI**. A headless
> L5: it as familiar REST endpoints: chat completions (with thinking modes), image
> L27: - **Operational hardening** — request queue with `Retry-After`, typed errors

## 星数曲线

```mermaid
xychart-beta
    title "stufently/gpt-web-gateway 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-07", "2026-12-25"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-26 18 → 2026-12-25 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4482074714bc` · [字段定义](../../DATASET.md)*
