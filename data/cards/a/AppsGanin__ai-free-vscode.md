# AppsGanin/ai-free-vscode

⭐ 62 · TypeScript · MIT · 推送 2026-10-25 · [GitHub](https://github.com/AppsGanin/ai-free-vscode) · 个人维护

**在 VS Code Copilot Chat 中免 API key 使用免费网页版 AI 模型**

一个 VS Code 扩展：通过 Playwright 浏览器会话登录各家网页版聊天服务，将其注册为 Copilot Chat 提供者，无需 API key 与计费。支持流式输出、思考模式与工具调用，并提供提交信息生成、按需行内补全和 "Fix with AI" 快速修复。Qwen 侧针对阿里云 WAF 实现直连加浏览器桥接的两级回退，Z.ai 全部经浏览器页面发送。README 明确警告账号可能被封禁或限流，任何提供方可能随时不稳定或失效。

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

- Playwright 浏览器会话登录，免 API key 使用网页版模型
- 支持流式输出、思考模式与工具调用
- 可添加任意 OpenAI 兼容端点（Ollama/LM Studio/网关）
- 同一提供者以 dsh-plugin-free-ai 插件接入 DeepSeek Harness

## 适用场景

- 没有付费 API 时在 Copilot Chat 里使用免费模型
- 从暂存区 diff 自动生成 commit message
- 手动触发行内代码补全与错误快速修复
- 在 DeepSeek Harness 的 Web/TUI/headless 模式中复用同一批模型

## 场景标签

`聊天机器人` `代码生成` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L16: **AI Free VSCode** connects free web-based models through a Playwright browser session and registers them as a Copi
> L130: 1. The extension registers a single Copilot Chat provider: `free-ai-vscode`.

## 星数曲线

```mermaid
xychart-beta
    title "AppsGanin/ai-free-vscode 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 54 --> 63
    line [55, 57, 58, 59, 60, 61, 62, 62]
```

2026-11-02 55 → 2026-12-05 62（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `620e4325dd71` · [字段定义](../../DATASET.md)*
