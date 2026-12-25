# olivaresai/olivares

⭐ 26 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/olivaresai/olivares) · [官网](https://olivares.ai) · 组织维护 · 中文 README

**在自有 Linux 服务器上集中运行多种 AI 编码工具与本地模型的控制台**

自托管的 AI 代理服务器与 Web 控制台：把各家官方编码代理（Claude Code、Codex、OpenCode 等原样程序）与本地模型部署在同一台自有 Linux 服务器上，用户经浏览器发起与管理会话。关键机制包括内核级会话隔离、密钥仅存服务器（每会话发独立令牌）、deny-closed 的动作前置检查、Ed25519 签名的哈希链审计账本与一键急停。开源版（AGPL-3.0）无人数限制，另有付费的 Engineer 与 Business 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内启动、跟随、暂停与恢复服务器上的代理会话，笔记本合上会话持续运行
- 会话受 Linux 内核隔离，密钥留存服务器、每会话使用独立令牌
- 四道 deny-closed 检查点（社区版含 Claude Code hook 与 MCP 工具调用门）
- olivares audit verify 校验哈希链、Ed25519 签名的执行记录

## 适用场景

- 团队在自有服务器上统一运行多种 AI 编码代理
- 需要在公司内网管控代理行为并留存可验证审计记录
- 用自有 GPU 上的本地模型驱动编码代理

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L6: Run the official AI coding agents and your local models on a Linux server you own, for one builder, an engineering t
> L31: - **Your own providers and local models.** A vendor sign-in, an API key, an OpenAI-compatible endpoint, or a model 
> L53: Each tool is its vendor's own program, unmodified, from its vendor or the ACP Registry. It signs in with each perso

## 星数曲线

```mermaid
xychart-beta
    title "olivaresai/olivares 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-26 22 → 2026-12-25 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bed5d3c2cecc` · [字段定义](../../DATASET.md)*
