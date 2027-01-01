# berkayturanci/voicebridge

⭐ 23 · JavaScript · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/berkayturanci/voicebridge) · [官网](https://berkayturanci.github.io/voicebridge/) · 个人维护

**用手机语音远程对话和操控 Claude Code 等编码代理**

基于 Node 的桥接服务：在手机浏览器上通过语音或文字与多个编码代理（Claude Code、Codex、Gemini CLI、Ollama、Aider、Antigravity）并行会话，提供每 30 秒语音进度播报、结束摘要、提交前语音回读和一键工具审批。语音识别默认走手机浏览器 Web Speech，可切换本地 Whisper；语音合成在设备端完成，经 Tailscale HTTPS 访问，支持访问令牌鉴权。提供 Mac/Windows 桌面宿主安装包与源码运行方式，许可为 PolyForm Noncommercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 6 个编码代理并行会话，可按会话名语音路由
- 语音识别可用手机浏览器或本地 Whisper（批量/流式）
- Tailscale HTTPS + 共享访问令牌访问，语音不经第三方付费语音服务
- 工具调用一键审批卡与全双工 WebSocket 多设备实时同步

## 适用场景

- 长重构跑测试时散步或做家务，用语音听进度和下指令
- 离开电脑时代理请求审批时用手机一键批准/拒绝
- 同时管理多个仓库上的编码代理会话

## 场景标签

`编码 Agent` `语音合成` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L10: **Talk to Claude Code, Codex, Gemini CLI, Ollama and more from your phone.
> L71: - 🤖 **6 supported agents** — **Claude Code**, **Codex**, **Antigravity**, **Ollama** (fully local), **Aider**, and 
> L81: - 🧩 **Modular Node architecture** — zero-dependency CommonJS architecture under `src/` (adapters, runners, services

## 星数曲线

```mermaid
xychart-beta
    title "berkayturanci/voicebridge 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 24
    line [17, 18, 19, 20, 21, 22, 23, 23]
```

2026-12-02 17 → 2027-01-01 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `99157f26b4d8` · [字段定义](../../DATASET.md)*
