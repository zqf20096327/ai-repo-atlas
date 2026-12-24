# RandyNorthrup/muse-spark-code

⭐ 23 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/RandyNorthrup/muse-spark-code) · [官网](https://github.com/RandyNorthrup/muse-spark-code#install-in-your-editor) · 个人维护

**把 Meta Muse Spark 模型接入多款编辑器的编码 Agent 客户端**

非官方项目，将 Meta 的 Muse Spark 模型以编码 Agent 形态接入编辑器：VS Code 系列通过扩展安装，Zed、JetBrains、Neovim、Emacs 通过 ACP agent 接入。聊天面板流式输出回答、以可审查 diff 读写文件、按权限模式执行命令、委派可观察的 subagent；支持会话记忆、麦克风语音听写、浏览器检查与 MCP。运行依赖用户自备凭据：Muse 订阅经 Muse Code CLI，或 Meta Model API key，key 不交给 CLI。MIT 许可，支持 15 种语言。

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

- 通过扩展与 ACP agent 接入 VS Code 系、Zed、JetBrains IDE、Neovim、Emacs
- 聊天回答、文件读写 diff 审查、权限模式命令执行与 subagent 委派
- MCP 服务器工具变更加锁校验，subagent 实时地图可观察
- 语音听写、浏览器检查（Chrome for Testing）、ESP32 硬件技能

## 适用场景

- 在自己常用的编辑器里使用 Meta Muse Spark 编码 Agent
- 通过 ACP 在 Zed/Neovim/Emacs 等编辑器接入同一个 Agent 引擎
- 用 Muse 订阅或 Meta Model API key 驱动编辑器内的编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: **Muse Spark Code** puts Meta's Muse Spark model to work in your editor as a
> L21: VS Code-based editors, and through its ACP agent in Zed, JetBrains IDEs,
> L26: through the Muse Code CLI, or on a Meta Model API key, and never hands the

## 星数曲线

```mermaid
xychart-beta
    title "RandyNorthrup/muse-spark-code 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-06", "2026-12-15", "2026-12-17", "2026-12-24"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 21, 22, 22]
```

2026-11-25 19 → 2026-12-24 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5717abd11783` · [字段定义](../../DATASET.md)*
