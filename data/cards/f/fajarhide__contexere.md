# fajarhide/contexere

⭐ 384 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/fajarhide/contexere) · [官网](https://omni.weekndlabs.com/docs) · 个人维护

**给 AI 编码代理压缩上下文并遮蔽密钥的 CLI 层**

作为钩子层织入 Claude Code、Codex、Cursor 等代理环境，在模型读取前改写工具输出：折叠代理已读过的文件为句柄引用、剔除构建/测试进度噪声、把输出中的密钥替换为 [REDACTED]，错误输出原样透传；附 contexere doctor 自检钩子、scan 按指纹列出已发送给 AI 的密钥、stats 统计节省量，单命令开销约 21ms。当前发布上下文与令牌层，技能、密钥保管库与跨机记忆标注为开发中。通过 Homebrew 与安装脚本分发，支持 macOS/Linux/WSL/Windows。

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

- 在模型读取前改写工具输出：压缩重复文件、剔除进度噪声、遮蔽密钥
- contexere scan 按指纹列出代理已发送的密钥，不暴露密钥本身
- 按 Full/Handoff-first/MCP-only 三档支持十余种代理环境
- doctor 命令检查各代理钩子是否触发与遮蔽，--mcp 可检查 MCP 服务器

## 适用场景

- 降低编码代理会话的令牌消耗
- 防止 .env 中的密钥被模型读取或继续外发
- 在多个代理工具间获得一致的上下文处理行为

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L17:  Contexere as one layer woven between Claude Code, Codex, Cursor, Gemini CLI, OpenClaw, Hermes, Pi and VS Code. Red
> L32: Contexere takes out what the model does not need, before the model reads it. Nothing is deleted: whatever it remove
> L82: |**Full** (rewrites tool output before the model reads it)|Claude Code, Codex CLI, Gemini CLI, OpenClaw, Hermes, Pi

## 星数曲线

```mermaid
xychart-beta
    title "fajarhide/contexere 星数(近 9 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-21", "2026-12-22"]
    y-axis "stars" 378 --> 385
    line [379, 380, 381, 380, 381, 382, 383, 384, 384]
```

2026-11-23 379 → 2026-12-22 384（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f63fddc9eaf6` · [字段定义](../../DATASET.md)*
