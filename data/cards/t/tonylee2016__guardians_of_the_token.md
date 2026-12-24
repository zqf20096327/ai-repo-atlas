# tonylee2016/guardians_of_the_token

⭐ 74 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/tonylee2016/guardians_of_the_token) · [官网](https://guardians-of-the-token.pages.dev) · 个人维护

**为 Claude Code/Codex/OpenCode 节省 token、拦截密钥泄露的本地守卫**

以 Python 包与 Claude Code 插件形式分发的本地防护工具：在大文件读取前估算 token 成本并在超阈值时要求确认，将冗长命令输出摘要后保存为可检索文件，在内容到达模型前替换 API 密钥、令牌、卡号等敏感值；另提供会话压缩前的冷启动恢复快照、面向 Claude Code 的网络/文件防火墙与 macOS 菜单栏应用。所有检查在本地运行，仅安装时联系 PyPI 与 Hugging Face 拉取本地模型，遥测默认关闭。支持 Claude Code、Codex CLI/app 与 OpenCode 三类客户端。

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

- 大读取前估算 token 成本并弹出 Yes/No 确认，超限输出摘要保存为文件
- 密钥/令牌/卡号等敏感值在模型可见前替换为占位符
- 压缩前保存会话快照，可用 /got-resume 恢复
- 面向 Claude Code 的网络/文件目标防火墙与本地仪表盘报告

## 适用场景

- 在 token 预算紧张时控制上下文窗口占用
- 防止 .env 等文件中的密钥随命令输出进入模型上下文
- 限制 agent 可访问的网络站点与敏感文件路径
- 长会话压缩后从快照恢复工作目标与上下文

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Guardians of the Token — Save tokens. Protect secrets. Control access.
> L13: filling the context window in Claude Code, Codex and OpenCode. In Claude
> L42: **Context guard.** Before a big `Read` or `WebFetch`, GOT estimates the token

## 星数曲线

```mermaid
xychart-beta
    title "tonylee2016/guardians_of_the_token 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-24"]
    y-axis "stars" 73 --> 84
    line [83, 74, 74]
```

2026-12-10 83 → 2026-12-24 74（-9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1f66a1fc5499` · [字段定义](../../DATASET.md)*
