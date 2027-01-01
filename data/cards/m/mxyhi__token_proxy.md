# mxyhi/token_proxy

⭐ 96 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mxyhi/token_proxy) · 个人维护 · 中文 README

**本地 AI API 网关：让多个 agent 共用你购买的全部模型订阅**

基于 yetone/magpie 分支的本地网关应用（Tauri/Rust/TypeScript），在 127.0.0.1:9208 提供 OpenAI Chat、OpenAI Responses、Anthropic Messages 与 Gemini 四种协议并相互转换。将用户已付费的订阅、API key 和本地模型汇入统一池，供 Claude Code、Codex、Gemini CLI 等数十种 agent 使用；提供路由组故障切换、订阅账号发现、隐私脱敏（默认关闭）、SQLite 记账与 CLI。发布 macOS/Windows/Linux 安装包，应用内自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地网关在 127.0.0.1:9208 说话四种协议并相互翻译（含流式、工具调用、推理）
- 订阅发现：读取 Claude Code/Codex 登录文件与系统钥匙串，跨 agent 复用订阅
- 路由组在多账号/多模型间故障切换，配额耗尽时自动接管
- 本地脱敏：密钥、邮箱等在请求离开本机前替换为占位符并回填

## 适用场景

- 让 Claude Code 用上 ChatGPT Pro 订阅、Codex 用上 Claude Max 订阅
- 一个账号配额用完自动切到下一个账号或模型，agent 不报错
- 多 agent 共享 memory、skills 与 MCP 服务器配置
- 在请求发出前在本机掩码提示词中的密钥与个人信息

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L42: Each agent keeps its model in its own file, in its own format, with its own keys and base URLs. A subscription you 
> L93: The gateway at `127.0.0.1:9208` speaks OpenAI Chat, OpenAI Responses, Anthropic Messages and Gemini, and translates
> L95:  How magpie fits together: your agents send requests to the magpie gateway at 127.0.0.1:9208, which routes them thr

## 星数曲线

```mermaid
xychart-beta
    title "mxyhi/token_proxy 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-23", "2027-01-01"]
    y-axis "stars" 93 --> 97
    line [94, 95, 96, 96]
```

2026-12-02 94 → 2027-01-01 96（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `17e243c10ccb` · [字段定义](../../DATASET.md)*
