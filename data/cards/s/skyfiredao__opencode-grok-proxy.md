# skyfiredao/opencode-grok-proxy

⭐ 4 · Rust · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/skyfiredao/opencode-grok-proxy) · 个人维护 · 中文 README

**把 Grok CLI 接入 OpenCode 的本地代理，自动配置连接与模型列表**

用 Rust 编写的本地代理，通过 ACP（Agent Client Protocol）将统一 Grok 2.x CLI 接入 OpenCode，提供流式回复、工具调用与模型目录自动同步；同时暴露 OpenAI 兼容的 HTTP 接口（/v1/chat/completions）供 API 客户端使用。启动时通过 cursor/list_available_models 获取模型目录并每小时刷新，自动写入 OpenCode 配置并备份原文件。要求单独安装并登录 Grok CLI；仅支持文本输入与单响应，不支持图像/音频与采样参数；提供会话持久化与空回复恢复机制。平台覆盖 Windows amd64、macOS arm64、Linux arm64/amd64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ACP 将 Grok CLI 流式接入 OpenCode，自动配置端点与模型列表
- 暴露 OpenAI 兼容 HTTP 接口，支持 Bearer 密码访问控制
- 模型目录每小时刷新，配置同步保留注释/其他 provider 并生成 .bak 备份
- 会话跨回合持续并在代理重启后恢复（sessions.db，90 天清理）

## 适用场景

- 在 OpenCode 中使用 Grok 账户的模型进行 Agent 编码会话
- 用 OpenAI 兼容 API 客户端调用本地 Grok CLI 流式对话
- 在 Plan/Build 模式间切换并桥接 MCP 工具调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use unified Grok 2.x native agent-host in OpenCode with streaming replies, tools, automatic connection setup and mod
> L118: |POST|`/v1/chat/completions`|Streaming or non-streaming chat|

## 星数曲线

```mermaid
xychart-beta
    title "skyfiredao/opencode-grok-proxy 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-23 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `9a7729cd7095` · [字段定义](../../DATASET.md)*
