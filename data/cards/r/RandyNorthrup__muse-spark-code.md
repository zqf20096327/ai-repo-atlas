# RandyNorthrup/muse-spark-code

⭐ 24 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/RandyNorthrup/muse-spark-code) · [官网](https://github.com/RandyNorthrup/muse-spark-code#install-in-your-editor) · 个人维护

**把 Meta Muse Spark 编码代理接入多种编辑器的扩展/ACP 客户端**

非官方项目，将 Meta 的 Muse Spark 模型以编码代理形式接入编辑器：VS Code、Cursor、Windsurf、VSCodium 通过扩展使用，Zed、JetBrains IDE、Neovim、Emacs 通过 ACP 代理使用。聊天面板流式回答、以可审查 diff 读写文件、按权限模式运行命令、支持可观察的子代理、语音听写与对话记忆。凭据走用户自己的 Muse 订阅（Muse Code CLI）或 Meta Model API key，不向 CLI 传递 key。MIT 许可，提供 Marketplace 与 Open VSX 分发，支持 15 种语言，通过 OpenSSF Best Practices。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过扩展与 ACP 代理覆盖 VS Code 系、Zed、JetBrains、Neovim、Emacs 等编辑器
- 可审查 diff 文件编辑、权限模式命令执行、可观察子代理
- 支持 MCP 工具、浏览器检查开发服务器、麦克风语音听写
- 运行于 Muse Code CLI 或 Meta Model API key，key 不交给 CLI

## 适用场景

- 在 Zed/Neovim/Emacs 等编辑器中使用 Meta Muse Spark 编码代理
- 以 diff 审查方式让代理修改代码并控制命令执行权限
- 为开发服务器做浏览器检查与多账户管理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **Muse Spark Code** puts Meta's Muse Spark model to work in your editor as a
> L21: VS Code-based editors, and through its ACP agent in Zed, JetBrains IDEs,
> L26: through the Muse Code CLI, or on a Meta Model API key, and never hands the

## 星数曲线

```mermaid
xychart-beta
    title "RandyNorthrup/muse-spark-code 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 19 --> 25
    line [20, 21, 22, 21, 22, 23, 24, 24]
```

2026-12-01 20 → 2026-12-30 24（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `af1c9c9c2ee8` · [字段定义](../../DATASET.md)*
