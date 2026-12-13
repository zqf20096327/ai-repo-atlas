# fajarhide/contexere

⭐ 383 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/fajarhide/contexere) · [官网](https://omni.weekndlabs.com/docs) · 个人维护

**给 AI 编码代理压缩工具输出、脱敏密钥的中间层 CLI**

一个嵌入在各编码代理（Claude Code、Codex、Cursor 等）与模型之间的命令行工具：在模型读取前改写工具输出——已读文件替换为单行句柄、构建/测试输出只留结果与失败、打印的 token/密码替换为 [REDACTED]，且被移除内容保留在本机可恢复。提供 doctor 检查钩子、scan 按指纹列出已泄漏密钥、stats 统计节省。skills/keys/memory 属规划中，当前发布的是上下文与 token 层。单条命令约 21 ms 开销。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在模型读取前改写工具输出，节省 token 且内容不删除、可一条命令找回
- 输出中的密钥/密码替换为 [REDACTED] 后再交给模型
- scan 按指纹列出代理已发送给 AI 的密钥并提示轮换
- 按支持程度分 Full/Handoff-first/MCP-only 三档接入 16+ 个代理宿主

## 适用场景

- 降低编码代理会话中噪音输出消耗的 token 费用
- 防止构建/测试命令输出中的凭据进入模型上下文
- 在多台机器、多个代理宿主间保持一致的代理环境（规划中）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Your AI agent, the same in every environment: its workflow, tools and access come with it, and its keys never reach
> L17:  Contexere as one layer woven between Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes, Pi and VS Code. Red
> L75: |**Full** (rewrites tool output before the model reads it)|Claude Code, Codex CLI, Gemini CLI, OpenClaw, Hermes, Pi

## 星数曲线

```mermaid
xychart-beta
    title "fajarhide/contexere 星数(近 10 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13"]
    y-axis "stars" 376 --> 384
    line [377, 378, 379, 380, 381, 380, 381, 382, 383, 383]
```

2026-11-14 377 → 2026-12-13 383（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `2239e05bcb16` · [字段定义](../../DATASET.md)*
