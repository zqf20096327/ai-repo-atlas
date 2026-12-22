# Lorenzo-Danilov/gobid-talos

⭐ 7 · TypeScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/Lorenzo-Danilov/gobid-talos) · [官网](https://gobidgroup.com) · 个人维护

**终端里的编码代理：读写代码、执行命令，自建 agent 循环**

以终端 TUI 为主界面运行的编码代理：读取代码、规划变更、编辑文件、执行命令并检查结果。从零实现 agent 循环、providers、工具、权限、沙箱、会话与记忆，零运行时依赖。提供六种权限模式（normal 到 bypassPermissions）、子代理与团队、跨会话记忆、MCP/插件/技能/钩子（兼容 Claude Code 与 Codex 包）、SDK、RPC 与 HTTP/WebSocket 后端，并有 VS Code 扩展。安装支持原生二进制或从源码构建（Bun/Node.js 20+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六种权限模式，配权限规则、网络过滤沙箱、密钥库与提交密钥扫描
- 接入多家模型供应商及任意 OpenAI 兼容端点，可用 Claude Code/Codex/ChatGPT 账号登录
- 60+ slash 命令、子代理与团队、跨会话持久记忆
- 零运行时依赖，提供原生二进制、Bun/Node.js 源码运行三种安装路径

## 适用场景

- 在终端中让代理按选定权限级别自主修改代码
- 用 plan 只读模式先分析陌生代码库再动手
- 通过 MCP、插件与技能扩展代理能力
- 多会话并行时用 --thin 共享代理进程降低内存占用

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: Talos reads your code, plans the change, edits files, runs commands and checks the result. You decide how much it m
> L85: Anthropic, OpenAI, Google, OpenRouter, xAI, DeepSeek, Mistral, Together, NVIDIA, MiniMax, Ollama, LM Studio and any
> L93: - **MCP, plugins, skills and hooks**, compatible with Claude Code and Codex packages

## 星数曲线

```mermaid
xychart-beta
    title "Lorenzo-Danilov/gobid-talos 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-10 4 → 2026-12-22 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `33dc4619f3be` · [字段定义](../../DATASET.md)*
