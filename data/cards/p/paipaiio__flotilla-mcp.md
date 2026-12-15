# paipaiio/flotilla-mcp

⭐ 25 · TypeScript · AGPL-3.0 · 推送 2026-10-16 · [GitHub](https://github.com/paipaiio/flotilla-mcp) · 个人维护 · 中文 README

**MCP 服务器：让 AI agent 批量安全管理多台 SSH 服务器**

以 MCP 协议向 AI agent 暴露 SSH 服务器舰队管理能力：target 表达式扇出命令到多台机器，支持并行/串行/rolling 熔断三种执行策略，提供 fleet-diff 跨机配置比对、SFTP 批量分发、tmux 持久会话与 systemd 管理。内置六层安全模型：永禁清单、角色×层级矩阵、审批门（MCP elicitation 弹窗）、哈希链审计日志与每日命令配额。支持本地 stdio 与带 token 鉴权的 HTTP Gateway 两种运行模式，npm 或 Docker 部署，要求 Node.js ≥ 20。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- target 表达式一条命令扇出 N 台机器，rolling 批次失败自动熔断
- 六层安全模型：策略矩阵、审批门、哈希链审计、命令配额
- fleet-diff 跨机比对命令输出与文件 sha256
- 本地 stdio 与 HTTP Gateway（token 鉴权、Web 控制台、MCP 聚合入口）双模式

## 适用场景

- 让 Claude Code 等客户端批量查看/操作生产服务器
- 全舰队版本与配置漂移检查
- 多机文件分发、目录同步与 systemd 服务管理
- 团队通过带 token 的网关端点统一接入并留审计

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Flotilla 把"逐台 SSH 20 台机器"变成"声明一次意图，安全地执行"。它让 AI agent 通过 MCP 协议接管你的整个服务器舰队——但每一步都有策略引擎、审批门和审计链兜底。
> L42: - 🛡️ **六层安全模型** — 永禁清单、角色×层级矩阵、资源白名单、审批门（MCP elicitation 弹窗 + JIT 免批）、哈希链审计、命令配额
> L61: 装在自己的 MacBook / 工作机上，MCP 以 stdio 方式跑在本机，接进 Claude Code、Codex、Kimi、Cursor 等：

## 星数曲线

```mermaid
xychart-beta
    title "paipaiio/flotilla-mcp 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-14 25 → 2026-12-15 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `09de78be818f` · [字段定义](../../DATASET.md)*
