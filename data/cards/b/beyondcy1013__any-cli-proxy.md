# beyondcy1013/any-cli-proxy

⭐ 5 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/beyondcy1013/any-cli-proxy) · 个人维护 · 中文 README

**将 CLI AI 代理封装为 OpenAI 兼容 API 的 PTY 网关**

用 Rust 实现的 HTTP/WebSocket 网关：在真实 PTY（Linux 用 tmux，Windows 用 ConPTY）中直接运行官方未修改的 CLI 代理，将终端会话包装为 OpenAI 兼容的 /v1/chat/completions 与 /v1/responses 接口，另提供终端消息读写 REST API、内嵌 xterm.js Web 控制台与 egui 桌面 GUI。保持有状态热会话并按 owner_key_id 与消息前缀哈希做多租户隔离；会话按 LRU 淘汰，配额耗尽时经本地轮换端点切换账号。提供 Linux/Windows 预编译二进制、npm 包装包与源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整 OpenAI API 对齐（/v1/models、chat/completions 流式、Responses API 9 事件 SSE）
- 在标准 PTY 中运行官方 CLI 代理，零逆向、零凭据提取
- 会话隔离（previous_response_id + 消息前缀哈希）与空闲 LRU 回收
- 配额耗尽自动账号轮换与 /model 自动切换

## 适用场景

- 让 Cursor、Open WebUI、Continue 等任意 OpenAI 客户端调用本地 CLI 代理
- 在服务器上以 systemd 服务形式通过局域网共享 CLI 代理会话
- 企业管理员通过 Web/GUI 终端实时审查每次 API 调用的执行过程
- 通过终端读写 API 对运行中的 CLI 会话做自动化操作

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Turn any CLI AI coding agent running in a real terminal into a standard OpenAI-compatible LLM API & terminal messa
> L28: CLI agents (**OpenAI Codex CLI**, **Claude Code**, **CodeBuddy**, **Gemini CLI**, etc.) live inside interactive ter
> L49:     C["OpenAI Clients / Automation<br/>(Cursor / Open WebUI / sub2api / curl)"] -->|HTTP / SSE + Bearer API Key| GW

## 星数曲线

```mermaid
xychart-beta
    title "beyondcy1013/any-cli-proxy 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-12 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1c6d45b6b628` · [字段定义](../../DATASET.md)*
