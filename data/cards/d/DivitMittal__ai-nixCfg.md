# DivitMittal/ai-nixCfg

⭐ 23 · Nix · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/DivitMittal/ai-nixCfg) · 个人维护

**用 Home Manager 模块为多种 AI 编码助手统一生成配置**

面向 Linux 与 macOS 的 Nix Home Manager 模块库：将 commands、skills、subagents 与 MCP servers 写入单一内容库，渲染为 Claude Code、Codex、OpenCode 等多个交互式 harness 的原生配置。覆盖 MCP registry 投影、推理网关（CLIProxyAPI 客户端）、凭据管理（agenix）、telemetry 关闭、36 个第一方 Nix derivation 打包，并提供 eval-time 测试与 CI。可复用模块与个人配置分层导出，网关本身由另一仓库 infra-nixCfg 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一内容库渲染为多种 harness 原生配置（frontmatter/prompts/skills/context files）
- MCP registry 按 harness 投影，覆盖文档、代码研究、语义搜索等用途
- LAN 推理网关集中管理 OAuth 会话与 provider key，支持 OpenAI/Anthropic 兼容接口
- 36 个第一方 Nix derivation，由 nvfetcher 与 CI 自动刷新

## 适用场景

- 在 Nix 配置中统一管理多个 AI 编码助手的 skills 与 MCP servers
- 为编码 agent 集中管理 provider 凭据并关闭遥测
- 跨 Linux/macOS 声明式复用同一套 agent 内容配置

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L2:  Nix home-manager modules and personal configurations for AI coding assistants, LLM tools, MCP integrations, voice i
> L24: |Shared semantics|Commands, skills, subagents and rules from one content library|

## 星数曲线

```mermaid
xychart-beta
    title "DivitMittal/ai-nixCfg 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-05", "2026-12-22", "2026-12-26"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-27 20 → 2026-12-26 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6b089e03f633` · [字段定义](../../DATASET.md)*
