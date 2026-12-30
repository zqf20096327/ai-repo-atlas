# Vednix/venice-web-proxy

⭐ 8 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Vednix/venice-web-proxy) · 个人维护

**把 Venice.ai 网页订阅转成 OpenAI 兼容本地 API 代理**

在本地或服务器上运行的代理服务：用用户的 Venice.ai Pro 账号登录网页端，将其 27 个免费文本模型与 7 个图像模型以 OpenAI 兼容 API 的形式暴露给本地应用，绕开单独计费的官方 API 额度。支持工具调用、图片与文档传输。提供 Windows/macOS/Linux 一键安装脚本与后台服务、模型筛选菜单、登录 cookie 管理。为非官方项目，依赖 venice.ai 网页端点，随时可能因站点变更失效；服务器部署受 Cloudflare 封锁影响。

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

- 将 Venice Pro 网页订阅的模型以 OpenAI 兼容 API 提供
- 支持工具调用、图片与文档（PDF/Word/Excel）传输
- Windows/macOS/Linux 安装脚本与后台服务（launchd/systemd）
- 可筛选应用可见模型列表，支持图像生成与编辑路由

## 适用场景

- 让 Open WebUI/Jan 等客户端使用 Venice 订阅里的模型
- 在 Codex/OpenCode 编码工具中接入 Venice 的 DeepSeek/GLM 模型
- 在家用服务器或 VPS 上部署，供多设备共享使用

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Use the AI models of your venice.ai subscription in your favourite apps (Open WebUI, Jan, OpenCode, Codex and anyt
> L5: Venice's API is billed separately: a Pro account includes only $1 a month of API use. Chat on the venice.ai **websit
> L91: - **Base URL:** `http://127.0.0.1:3456/v1` on the same computer, or `http://<the proxy computer's IP>:3456/v1` from

## 星数曲线

```mermaid
xychart-beta
    title "Vednix/venice-web-proxy 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 6, 7, 8, 8]
```

2026-12-10 3 → 2026-12-30 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `65ff5e2025b4` · [字段定义](../../DATASET.md)*
