# tonylee2016/guardians_of_the_token

⭐ 74 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/tonylee2016/guardians_of_the_token) · [官网](https://guardians-of-the-token.pages.dev) · 个人维护

**为 Claude Code 与 Codex 提供上下文节省与密钥脱敏的本地守卫**

以 Claude Code 插件/Codex 本地工具形式运行的守护程序：在大文件读取或网页抓取前估算 token 成本并弹出确认，超限命令输出改为摘要并落盘，疑似离题 prompt 先拦截（由小模型判定），会话压缩前保存快照支持恢复，并对 API key、密码、卡号等敏感值在送达模型前替换为占位符。全部处理在本机完成，提供 pipx/pip 安装与 guardians-install 一键接入。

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

- 大读取前 token 成本估算与 Yes/No 确认（超窗口 20% 触发）
- 敏感值替换为 GOT_REDACTED 占位符后再送模型
- 压缩前快照保存目标/文件/命令，/got-resume 恢复
- tokens 与 dollars saved 的本地报表与仪表盘

## 适用场景

- 防止 agent 会话因读取大文件耗尽上下文
- 在 .env 等文件内容送入模型前扫描并脱敏
- 长时间编码会话压缩后从快照恢复工作状态

## 场景标签

 · 领域:开发者工具/LLM 使用治理

## 证据(README 行号)

> L12: **Guardians of the Token** keeps agentic coding sessions from wasting context
> L72: |Claude Code|`Read`, `Bash`, `WebFetch`, oversized output, off-topic prompts, resume before compaction, and secrets

## 星数曲线

```mermaid
xychart-beta
    title "tonylee2016/guardians_of_the_token 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 73 --> 84
    line [83, 74, 74]
```

2026-12-10 83 → 2026-12-17 74（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `8ed352ff340a` · [字段定义](../../DATASET.md)*
