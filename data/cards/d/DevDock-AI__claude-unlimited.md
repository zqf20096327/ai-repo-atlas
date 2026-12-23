# DevDock-AI/claude-unlimited

⭐ 414 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DevDock-AI/claude-unlimited) · [官网](https://github.com/DevDock-AI/claude-unlimited#readme) · 组织维护

**给 Claude Code 池化多个订阅与 API key，额度用尽自动轮换不断会话**

本地运行的账号池代理：将 Claude Pro/Max/Ultra、ChatGPT/Codex、Grok 订阅及 Anthropic/Gemini API key 汇集为一个供应池，供 Claude Code CLI 使用；某账号达到用量上限时在请求间隙切换到下一个账号，会话与上下文不中断。非订阅账号的请求被转换为 Anthropic API 形状，支持流式输出与模型映射配置。提供本地仪表盘展示用量、成本与活动日志，凭据存于操作系统密钥库，无遥测。通过一键脚本安装，需 Python 3.10+、git 与 claude CLI；macOS 为主要开发测试平台，Windows/Linux 为尽力支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号混合池在请求间隙自动轮换，会话不中断
- Codex/Grok/Gemini 账号翻译为 Anthropic API 形状供 Claude Code 使用
- 本地仪表盘：用量条、成本追踪、按项目归因、活动日志
- 100% 本地：无账号、无遥测，凭据存于 Keychain/Secret Service/DPAPI

## 适用场景

- Claude Code 会话中额度用尽时无缝切到下一个订阅账号
- 把 ChatGPT/Codex、Grok 订阅混入同一个账号池使用
- 本地查看各账号用量、成本与请求归属统计

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: Anthropic and Gemini API keys, into one continuous supply for Claude Code. When an account runs dry, the next one ta
> L58: |🔄|**Seamless rotation** — the handover happens between requests. Your session never breaks, never prompts, never r
> L72: |🔒|**100% local** — no account, no telemetry, no cloud. Your credentials never leave your machine.|

## 星数曲线

```mermaid
xychart-beta
    title "DevDock-AI/claude-unlimited 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 352 --> 419
    line [357, 359, 361, 362, 363, 364, 366, 368, 378, 380, 383, 386, 388, 390, 394, 397, 400, 407, 406, 411, 413, 414, 414]
```

2026-11-24 357 → 2026-12-23 414（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `7db719a18623` · [字段定义](../../DATASET.md)*
