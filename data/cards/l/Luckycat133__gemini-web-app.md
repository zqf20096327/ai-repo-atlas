# Luckycat133/gemini-web-app

⭐ 8 · Swift · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Luckycat133/gemini-web-app) · [官网](https://github.com/Luckycat133/gemini-web-app/releases/latest) · 个人维护 · 中文 README

**macOS 控制中心：把本地 Gemini Web 会话接入 Claude Code/Cursor/Codex**

原生 macOS 14+ SwiftUI 应用与菜单栏程序，管理本地 Anthropic/OpenAI 兼容网关（gemini-web-gateway）、MCP 服务器与原生自动审批器。提供实时队列与并发调节（无需重启的 PATCH 配置）、粘性会话提示缓存、一键 Chrome cookie 刷新、两步 macOS 权限引导及 SHA-256 校验热更新。仅通过本机 127.0.0.1 通信，无遥测、不记录提示词。依赖本地运行的同名网关（>=0.1.9），为非官方社区项目，生产用途建议官方 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Anthropic + OpenAI 兼容网关，端点 http://127.0.0.1:18090
- 实时队列/并发监控与零重启 PATCH 配置调节
- 一键 Chrome cookie 刷新与 SHA-256 校验热更新
- 开放 Control Plane HTTP 规范，供社区构建 Windows/Web/TUI 前端

## 适用场景

- 在 Claude Code/Cursor/Codex 中使用本地 Gemini Web 订阅会话
- 在 IDE 内通过 MCP 注册一键调用 Deep Research 与图像生成
- 集中监控本地网关的队列、缓存命中率与逐模型遥测

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Gemini Web Studio** (`gemini-web-app`) is a native macOS 14+ SwiftUI control hub and menu bar app modeled on Googl
> L36: Once `gemini-web-gateway` is running locally via Studio on `http://127.0.0.1:18090`:
> L67: - **Open Control Plane Spec** (`docs/CONTROL_PLANE_SPEC.md`): Documented HTTP/JSON contract for `gemini-web-gateway

## 星数曲线

```mermaid
xychart-beta
    title "Luckycat133/gemini-web-app 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8]
```

2026-12-21 6 → 2026-12-25 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `481510f5fd6f` · [字段定义](../../DATASET.md)*
