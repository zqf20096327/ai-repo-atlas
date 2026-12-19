# directionally-local/autopilot

⭐ 223 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/directionally-local/autopilot) · [官网](https://directionallylocal.com/autopilot) · 组织维护

**开源终端编程 Agent 与 SDK，自带密钥接入 25+ 模型服务商**

运行在终端里的编程 Agent，提供交互式会话与 Headless SDK（createAgentSession API 与 JSONL-over-stdio RPC）两种形态。模型接入方式：GitHub 登录的免费额度、自带 API key（OpenRouter/OpenAI/DeepSeek 等 25+ 服务商）或本地 vLLM/OpenAI 兼容服务器。机制包括 Plan/Edit/Auto 模式、破坏性操作守卫与 /undo 恢复点、凭据文件读取拦截、子 Agent 委派、LSP+MCP、SQLite+embeddings 跨会话记忆、每轮计费成本统计。安装方式有 curl 脚本（dl 安装器）、npm 全局安装、Homebrew 与 npx。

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

- 自带密钥接入 OpenRouter/OpenAI/DeepSeek/Ollama 等 25+ 服务商，支持本地 vLLM
- Plan/Edit/Auto 三模式与不可逆操作守卫、/undo 恢复点、/audit 风险报告
- LSP 语义代码智能 + MCP 扩展 + SQLite/embeddings 跨会话记忆
- Headless SDK 支持长时无人值守任务与检查点续跑

## 适用场景

- 在终端里用自带 API key 驱动编程 Agent 改代码、修 bug
- 用自己的 GPU 通过 vLLM 私有运行模型做代码任务
- 基于 Headless SDK 在其之上构建自动化编程流程
- 从 Claude Code/Cursor 等工具导入既有配置与命令直接使用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13:  The open-source coding agent inside dl. It doesn't ask permission.
> L14:  Free DeepSeek V4.1 Flash tokens every week with a GitHub sign-in, no credit card, and GPT-6 too once you've used d
> L30: On the free tier, model calls go through Directionally Local's free tier service to its model host; it keeps usage 

## 星数曲线

```mermaid
xychart-beta
    title "directionally-local/autopilot 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-16", "2026-12-19"]
    y-axis "stars" 219 --> 224
    line [220, 221, 220, 222, 223, 223]
```

2026-11-20 220 → 2026-12-19 223（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e602d0d993f` · [字段定义](../../DATASET.md)*
