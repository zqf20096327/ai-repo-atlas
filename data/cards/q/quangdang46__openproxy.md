# quangdang46/openproxy

⭐ 40 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/quangdang46/openproxy) · 个人维护

**本地 AI 网关：为编码工具聚合 40+ 提供商并自动回退路由**

以 Rust 编写的本地 AI 网关与 Web 面板：对外暴露 OpenAI/Anthropic/Gemini 兼容 API（/v1、/v1beta），后端对接大型提供商目录（171/173 条目已接入），支持自定义 OpenAI/Anthropic 兼容节点、带回退与账号轮换的 combo、按 API key 的模型访问控制。面板管理提供商、用量、OAuth/web-login 账号与 CLI 工具配置。提供安装脚本（暂无 release）、Docker 与源码三种运行方式；Windows/macOS Intel 无可安装产物，Windows/macOS 运行时未经验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI/Anthropic/Gemini 兼容 API（含流式、工具调用、embeddings、图像、音频）
- 171/173 条提供商目录接入，支持 combo 回退与账号轮换
- 面板密码登录、OIDC/SAML SSO、OAuth/device-code 账号接入
- 内置 browsermcp MCP 服务器，经 CDP 驱动 Chromium 池

## 适用场景

- 将 Claude Code、Cursor 等编码工具指向本地 /v1 端点并统一管理密钥
- 配置多个提供商账号，在配额或故障时自动回退轮换
- 在仪表盘查看用量并按 key 设置配额与访问控制

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: OpenProxy is a local AI gateway + dashboard: an
> L17: - **Compatible APIs** — `/v1/chat/completions` (streaming + tool
> L21: - **Providers & routing** — a large provider catalog (171 of 173

## 星数曲线

```mermaid
xychart-beta
    title "quangdang46/openproxy 星数(近 11 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 29 --> 41
    line [30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40]
```

2026-12-01 30 → 2026-12-31 40（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f284ae2bb5d5` · [字段定义](../../DATASET.md)*
