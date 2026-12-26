# oh-dsh-plugins/dsh-gpt-adapter

⭐ 3 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/oh-dsh-plugins/dsh-gpt-adapter) · 组织维护 · 中文 README

**DSH 的 GPT 模型适配插件，复用现有 Codex 环境配置**

面向 DeepSeek Harness（DSH）用户的第三方插件，将 GPT 模型接入 DSH：自动发现上游模型、支持 OpenAI Responses 与 Chat Completions 协议、提供推理等级选择与上下文窗口配置（Default/516K/1M/Custom）。可直接读取既有 Codex 环境的 config.toml、AGENTS.md 指令、skills 与 MCP 服务器配置，无需移动或改写原文件。限制：仅支持列出的 DSH 特定版本构建，需要 Node.js ^24.22.3 或 >=26.13.1；推理等级与速度档位的实际可用性取决于上游网关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现上游 GPT 模型并在 DSH 原生模型页管理
- 读取 Codex 指令、skills、插件资源与 MCP 配置而不移动原文件
- 按模型配置上下文窗口（Default/516K/1M/Custom）
- 插件 UI 支持简体中文与英文双语词典

## 适用场景

- 在 DSH 中使用 GPT 模型并选择推理等级
- 复用已有的 Codex 指令文件与 skills 而不迁移
- 将 Codex 的 MCP 服务器配置导入 DSH Agent 会话

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: A third-party plugin for DeepSeek Harness (DSH) that adapts GPT models and reuses your existing Codex environment. R
> L16: - Reuse Codex instruction files, local and plugin skills, and MCP servers.
> L54: 1. Open **Settings → Models** and configure the provider's base URL, API key, and model list. OpenAI Responses and 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `587e34bd8806` · [字段定义](../../DATASET.md)*
