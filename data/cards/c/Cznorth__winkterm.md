# Cznorth/winkterm

⭐ 32 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Cznorth/winkterm) · [官网](https://cznorth.github.io/winkterm/) · 个人维护 · 中文 README

**AI 直接在你的终端里输入命令的开源 AI 终端**

WinkTerm 是一个开源 AI 终端：AI 与用户共享同一 PTY，命令直接写入 shell 输入行，用户按 Enter 执行、可编辑或取消。功能包括终端内 # 问答、侧边栏对话面板、SSH 连接与文件传输、持久聊天历史、流式恢复，以及供外部 Agent（Claude Code、Cursor 等）远程驱动终端的认证 HTTP API 与可安装技能。LLM 接入支持 OpenAI/Anthropic/Ollama 及任意 OpenAI 兼容端点，或通过 Codex OAuth 使用 ChatGPT 订阅。通过 docker compose 或桌面安装包（Windows/macOS）部署，Web 访问受访问密钥保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享 PTY：AI 直接写入终端输入行，用户确认后执行
- HTTP Agent API：原子执行返回 exit_code 与 cwd，支持 SSE 实时输出与技能包安装
- 多模型接入：BYO LLM（OpenAI 兼容端点）与 Codex OAuth 登录
- SSH 连接管理与文件传输，Agent 与用户共享同一会话池

## 适用场景

- 在 SSH 运维会话中让 AI 直接补全修复命令
- 让外部 AI Agent 远程驱动终端完成排查任务
- 自托管一个可接入自选 LLM 的 AI 终端

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5:  AI that shares your terminal session.
> L53: - **Shared PTY Session** — AI and user operate in the same terminal process. No copy-paste, no "run this command" w
> L66: - **Multi-Model Support** — Bring your own LLM (OpenAI, Anthropic, Ollama, any compatible endpoint), or sign in wit

## 星数曲线

```mermaid
xychart-beta
    title "Cznorth/winkterm 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-12-21"]
    y-axis "stars" 29 --> 33
    line [30, 31, 32, 32]
```

2026-11-22 30 → 2026-12-21 32（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `92879b12221a` · [字段定义](../../DATASET.md)*
