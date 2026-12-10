# johngbl/qwenproxy

⭐ 50 · TypeScript · ISC · 推送 2026-12-10 · [GitHub](https://github.com/johngbl/qwenproxy) · [官网](https://www.npmjs.com/package/qwenproxy-cli) · 个人维护

**为 AI 编码客户端提供 Qwen 网页版兼容 API 的本地网关**

以 npm CLI 形式分发的 API 网关，把 Claude Code、OpenAI Codex、OpenCode、Cursor 等编码代理与客户端的请求转接到 chat.qwen.ai 网页服务。提供 OpenAI 与 Anthropic 兼容端点（chat/completions、messages、responses）、图像与视频生成端点，通过无头 Chromium 驱动网页会话，内置多账号轮换、配额到期切换、4 种会话模式、自修复工具调用解析器、TUI 面板与 Prometheus 指标。需注册 Qwen 网页账号；账号凭据加密存于 SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | ISC |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 与 Anthropic 兼容端点，含 Responses API 与 Anthropic Messages API
- 多账号批量导入、轮换与配额重置时的无缝切换
- 交互式 TUI 面板（qpx）与 qpx sync 一键配置编码客户端
- 图像与视频生成端点及 /health、/metrics 可观测性接口

## 适用场景

- 让 Claude Code/Codex 等编码代理通过 Qwen 网页账号工作
- 在多个 Qwen 账号间自动轮换以应对每日配额限制
- 为本地工具暴露 OpenAI/Anthropic 格式的统一端点
- 通过 TUI 监控账号状态、会话模式与流量指标

## 场景标签

`模型网关` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: High-performance OpenAI- and Anthropic-compatible API gateway that bridges modern AI coding agents and clients (Clau
> L28: - **Native OpenAI & Anthropic Compatibility** — `/v1/chat/completions`, `/v1/models`, `/v1/messages` (**native Anth

## 星数曲线

```mermaid
xychart-beta
    title "johngbl/qwenproxy 星数(近 9 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-21", "2026-11-27", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 41 --> 51
    line [42, 43, 44, 46, 47, 48, 49, 50, 50]
```

2026-11-11 42 → 2026-12-10 50（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1242d29b5de7` · [字段定义](../../DATASET.md)*
