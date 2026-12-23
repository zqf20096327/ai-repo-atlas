# m2dumpling/pawbot

⭐ 36 · Python · MIT · 推送 2026-10-28 · [GitHub](https://github.com/m2dumpling/pawbot) · 个人维护 · 中文 README

**自托管 AI agent 运行时：WebUI/终端/聊天多入口+录制回放评测**

自托管的 AI agent 运行时，可读写文件、运行 shell 命令、搜索网页、调用 MCP 工具、维护会话记忆与定时任务；通过 WebUI、终端 TUI、API 与聊天渠道四个入口共享同一会话与配置。核心机制是 Record & Replay：录制一轮真实的模型响应与工具观察，离线重放当前代码，不产生新的 provider 请求、token 费用或真实工具副作用，用于调试、回归测试与重构。以 Python 包发布，需 Python 3.11+ 与 uv，源码开发另需 Bun。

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

- Record & Replay：录制 agent 回合后离线重放，无新请求/token 成本/工具副作用
- WebUI、CLI/TUI、API 与聊天渠道共享同一 agent 会话与配置
- 接入 MCP 服务器与扩展，支持 Anthropic、OpenAI 兼容端点、本地模型与回退预设
- 执行轨迹查看、OTLP 导出与 Promptfoo 评测支持

## 适用场景

- 自托管一个可执行文件操作与命令的 agent
- 在不产生 token 费用的情况下对 agent 改动做回归验证
- 调试 agent 编排循环的可靠性问题
- 从浏览器发起会话并继续到终端或聊天应用

## 场景标签

`Agent 框架` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L7: ### A self-hosted AI agent for your browser, terminal, and chat apps.
> L17: The feature that makes pawbot different is **Record & Replay**:
> L50: - Use Anthropic, OpenAI-compatible endpoints, local models, fallbacks, and

## 星数曲线

```mermaid
xychart-beta
    title "m2dumpling/pawbot 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-20", "2026-12-23"]
    y-axis "stars" 35 --> 38
    line [37, 36, 36]
```

2026-11-24 37 → 2026-12-23 36（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `565dcd10dcd0` · [字段定义](../../DATASET.md)*
