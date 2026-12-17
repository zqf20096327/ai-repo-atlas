# tonylee2016/guardians_of_the_token

⭐ 74 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/tonylee2016/guardians_of_the_token) · [官网](https://guardians-of-the-token.pages.dev) · 个人维护

**为 Claude Code/Codex/OpenCode 提供本地令牌与隐私防护**

GOT 以本地方式运行于 Claude Code、Codex CLI/app 和 OpenCode 中，通过 hooks 与 MCP 在高风险动作前介入：大文件/网页读取前估算 token 成本并询问，超长命令输出改为先失败项摘要并存盘，长会话偏题提示词先拦截（由小型本地模型判定），会话压缩前保存快照供 /got-resume 恢复，并对文件与输出中的密钥、令牌等敏感值替换占位符。防护全程在本机运行，默认关闭遥测，仅联网 PyPI/Hugging Face 获取安装包与本地模型。MIT 许可，经 pipx/pip 或 Claude Code 插件市场安装。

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

- 大读取前估算 token 成本，超窗口 20% 时弹出 Yes/No 询问
- 命令输出摘要存盘、密钥替换为占位符、偏题提示词拦截
- 会话压缩前保存目标与文件快照，支持 /got-resume 恢复
- guardians-report/dashboard 输出节省的 token 与费用

## 适用场景

- 长会话 coding agent 频繁触顶上下文窗口时控制 token 消耗
- 防止 .env、API key 等敏感内容被发送给模型
- 多客户端（Claude Code/Codex/OpenCode）统一接入防护

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: **Guardians of the Token** keeps agentic coding sessions from wasting context
> L13: and leaking secrets. It runs locally in Claude Code, Codex and OpenCode, and steps in
> L43: **Context guard.** Before a big `Read` or `WebFetch`, GOT estimates the token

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `94c0cdd799ab` · [字段定义](../../DATASET.md)*
