# dhaupin/vant

⭐ 16 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/dhaupin/vant) · [官网](https://vant.creadev.org) · 个人维护

**面向长期自主 agent 的记忆优先 OS：文件化记忆+MCP 接入**

以 Markdown 文件为记忆载体的 agent 运行层：agent 唤醒时读取 models/ 下的身份、目标与教训，休眠时写回，git 历史即记忆谱系。提供键值记忆存储、带 rerank 的语义检索、git 背书的引用、写前日志与原子写入的崩溃安全、沙箱能力与 escrow 审批的安全链。通过 MCP 服务器（端口 3457）向任意 MCP 客户端暴露工具，支持多 brain、多 agent 与代际继承。npm 全局安装或 Docker 运行，附带 React 仪表盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆为纯 Markdown 文件，git 历史构成记忆谱系，脱离后仍可用 cat 读取
- MCP 服务器自动将模块面暴露为工具，任意 MCP 客户端可接入
- 三套记忆系统：brain 文件、带 TTL 的键值存储、带 rerank 的语义检索
- 写前日志+原子写入的崩溃安全与 fail-closed 安全链

## 适用场景

- 让长期运行的自主 agent 在会话间保留与继承记忆
- 通过 MCP 给任意 agent 客户端接入记忆/存储/检索工具
- 用 git 同步在多台机器间迁移 agent 记忆状态

## 场景标签

`Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L11: Vant is the memory-first agent OS. The soul is a brain: memory files the agent reads when it wakes and writes when 
> L61: The server listens on `127.0.0.1:3457` and auto-wires the module surface into tools: brain read and write, memory s
> L78: |**MCP Server**|Auto-wired JSON-RPC tools for any MCP client (optional)|

## 星数曲线

```mermaid
xychart-beta
    title "dhaupin/vant 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b9567db0d5a6` · [字段定义](../../DATASET.md)*
